# Implementation procedure

## Server side

### Add JWT ruby library
```ruby
# Gemfile
gem 'jwt'
```

### Create Auth helper module
```ruby
require 'jwt'

module AuthToken
  def AuthToken.issue_token(payload)
    # Set expiration to 24 hours.
    JWT.encode(payload, Rails.application.secrets.secret_key_base, claims: { exp: 86400 })
  end

  def AuthToken.valid?(token)
    begin
      JWT.decode(token, Rails.application.secrets.secret_key_base)
    rescue
      false
    end
  end
end
```

### Generate & manage secret keys
How to do it ? Seems to be stored in `config/secrets.yml`.

### Add `User` model and secure its password
```ruby
require 'bcrypt'

class User
  include Mongoid::Document
  include Mongoid::Timestamps
  include BCrypt

  attr_accessor         :password, :password_confirmation
  attr_protected        :password_hash
  
  field :email,         :type => String
  field :password_hash, :type => String
  field :accept_terms,  :type => Boolean
  
  validates_presence_of :email, :message => "Email Address is Required."
  validates_uniqueness_of :email, :message => "Email Address Already In Use. Have You Forgot Your Password?"
  validates_format_of :email, :with => /^[-a-z0-9_+\.]+\@([-a-z0-9]+\.)+[a-z0-9]{2,4}$/i, :message => "Please Enter a Valid Email Address."
  validates_acceptance_of :accept_terms, :allow_nil => false, :accept => true, :message => "Terms and Conditions Must Be Accepted."
  validates_length_of :password, :minimum => 8, :message => "Password Must Be Longer Than 8 Characters."
  validates_confirmation_of :password, :message => "Password Confirmation Must Match Given Password."
  
  before_save :encrypt_password
  
  def self.find_by_email(email)
    first(conditions: { email: email })
  end
  
  def self.authenticate(email, password)
    if password_correct?(email, password)
      # Success!
      true
    else
      # Failed! :(
      false
    end
  end
  
  def self.password_correct?(user_email, password)
    user = find_by_email user_email
    return if user.nil?
    user_pass = Password.new(user.password_hash)
    user_pass == password
  end
  
  protected
  
  def encrypt_password
    self.password_hash = Password.create(@password)
  end
end
```

### Create auth-related routes
```ruby
Rails.application.routes.draw do
  namespace :api do
    resources :messages, only: [:index, :create, :destroy]
  end

  match '/auth/register',     to: 'auth#register',     via: 'post'
  match '/auth/authenticate', to: 'auth#authenticate', via: 'post'
  match '/auth/token_status', to: 'auth#token_status', via: 'get'
end
```

### Create `AuthController`
Responsible for handling "auth" routes.
```ruby
class AuthController < ApplicationController
  require 'auth_token'

  def register
    user = User.new(user_params)
    if user.save
      token = AuthToken.issue_token({ user_id: user.id })
      render json: { user: user,
                     token: token }
    else
      render json: { errors: user.errors }
    end
  end

  def authenticate
    user = User.find_by(email: params[:email].downcase)
    if user && user.authenticate(params[:password])
      token = AuthToken.issue_token({ user_id: user.id })
      render json: { user: user,
                     token: token }
    else
      render json: { error: "Invalid email/password combination" }, status: :unauthorized
    end
  end

  def token_status
    token = params[:token]
    if AuthToken.valid? token
      head 200
    else
      head 401
    end
  end

  private

    def user_params
      params.permit(:email, :password, :password_confirmation)
    end
end
```

### Create `Api::BaseController`
All API controllers, should inherit from this controller. It responsible of authorization verification before other actions.
```ruby 
module Api
  class BaseController < ApplicationController
    require 'auth_token'

    before_action :authenticate

    private

      def authenticate
        begin
          token = request.headers['Authorization'].split(' ').last
          payload, header = AuthToken.valid?(token)
          @current_user = User.find_by(id: payload['user_id'])
        rescue
          render json: { error: 'Authorization header not valid'}, status: :unauthorized
        end
      end
  end
end
```

### Add authentication `before_action` filter in controllers
Example:
```ruby
module Api
  class MessagesController < Api::BaseController
    before_action :correct_user, only: :destroy

    def index
      messages = @current_user.messages
      render json: messages, root: false
    end

    def create
      message = @current_user.messages.build(message_params)
      if message.save
        render json: message, root: false
      else
        render json: { error: 'Internal Server Error'}, status: :internal_server_error
      end
    end

    def destroy
      @message.destroy
      render json: {}, status: :no_content
    end

    private
      def message_params
        params.permit(:body)
      end

      def correct_user
        @message = @current_user.messages.find_by(id: params[:id])
        render json: { error: 'Message not found' }, status: :not_found if @message.nil?
      end
  end
end
```

## Client side

### Create user & auth routes
```javascript
angular.module('app')
  .config(function($stateProvider, $urlRouterProvider, AccessLevels) {

    $stateProvider
      .state('anon', {
        abstract: true,
        template: '<ui-view/>',
        data: {
          access: AccessLevels.anon
        }
      })
      .state('anon.home', {
        url: '/',
        templateUrl: 'home.html'
      })
      .state('anon.login', {
        url: '/login',
        templateUrl: 'auth/login.html',
        controller: 'LoginController'
      })
      .state('anon.register', {
        url: '/register',
        templateUrl: 'auth/register.html',
        controller: 'RegisterController'
      });

    $stateProvider
      .state('user', {
        abstract: true,
        template: '<ui-view/>',
        data: {
          access: AccessLevels.user
        }
      })
      .state('user.messages', {
        url: '/messages',
        templateUrl: 'user/messages.html',
        controller: 'MessagesController'
      });

    $urlRouterProvider.otherwise('/');
  });
```

### Create `login` component

#### Create `login` form
```html
<form name="loginForm" ng-controller="LoginController"
      ng-submit="login(credentials)" novalidate>

  <label for="username">Username:</label>
  <input type="text" id="username"
         ng-model="credentials.username">

  <label for="password">Password:</label>
  <input type="password" id="password"
         ng-model="credentials.password">

  <button type="submit">Login</button>

</form>
```
Example 2:
```html
<alert class="alert" ng-repeat="error in errors" type="danger">{{error.error}}</alert>
<form name="loginForm" class="form-signin" novalidate>
  <div class="control-group">
    <input type="email" class="form-control" placeholder="email" name="email" ng-model="user.email" required>
    <div ng-show="loginForm.email.$dirty" ng-messages="loginForm.email.$error">
      <div ng-message="required">
        You forgot the email address.
      </div>
      <div ng-message="email">
        That is not a well formed email address.
      </div>
    </div>
  </div>
  <div class="control-group">
    <input type="password" class="form-control" placeholder="password" name="password" ng-model="user.password" required>
    <div ng-show="loginForm.password.$dirty" ng-messages="loginForm.password.$error">
      <div ng-message="required">
        You forgot the password.
      </div>
    </div>
  </div>

  <input type="submit" class="btn btn-lg btn-primary btn-block" ng-click="login()" value="Login" />
  Please keep in mind that this demo is <strong>NOT</strong> using SSL so don't use your habitual password
</form>
```

#### Create `loginCtrl`.
```javascript
.controller('LoginController', function ($scope, $rootScope, AUTH_EVENTS, AuthService) {
  $scope.credentials = {
    username: '',
    password: ''
  };
  $scope.login = function (credentials) {
    AuthService.login(credentials).then(function (user) {
      $rootScope.$broadcast(AUTH_EVENTS.loginSuccess);
      $scope.setCurrentUser(user);
    }, function () {
      $rootScope.$broadcast(AUTH_EVENTS.loginFailed);
    });
  };
})
```
Example 2:
```javascript
angular.module('app')
  .controller('LoginController', function($scope, $state, Auth) {
    $scope.errors = [];

    $scope.login = function() {
      if ($scope.loginForm.$valid) {
        $scope.errors = [];
        Auth.login($scope.user).success(function(result) {
          $state.go('user.messages');
        }).error(function(err) {
          $scope.errors.push(err);
        });
      }
    };
  });
```

### Create `signUp` component
#### Create `signUp` form
```html
<form name="registerForm" class="form-signin" novalidate>
  <div class="control-group">
    <input type="email" class="form-control" placeholder="email" name="email" ng-model="user.email" required>
    <div ng-show="registerForm.email.$dirty" ng-messages="registerForm.email.$error">
      <div ng-message="required">
        You forgot the email address.
      </div>
      <div ng-message="email">
        That is not a well formed email address.
      </div>
    </div>
  </div>
  <div class="control-group">
    <input type="password" class="form-control" placeholder="password" name="password" ng-model="user.password" required>
    <div ng-show="registerForm.password.$dirty" ng-messages="registerForm.password.$error">
      <div ng-message="required">
        You forgot the password.
      </div>
    </div>
  </div>
  <div class="control-group">
    <input type="password" class="form-control" placeholder="confirm password" name="confirmpassword" ng-model="user.confirmPassword" required>
    <div ng-show="registerForm.confirmpassword.$dirty" ng-messages="registerForm.confirmpassword.$error">
      <div ng-message="required">
        You forgot the password confirmation.
      </div>
    </div>
  </div>

  <input type="submit" class="btn btn-lg btn-primary btn-block" ng-click="register()" value="Create Account" />
  Please keep in mind that this demo is <strong>NOT</strong> using SSL so don't use your habitual password
</form>
```

#### Create `signUpCtrl`
```javascript
angular.module('app')
  .controller('RegisterController', function($scope, $state, Auth) {
    $scope.register = function() {
      Auth.register($scope.user).then(function() {
        $state.go('anon.home');
      });
    };
  });
```

### Define constants
#### `USER_ROLES`
Example 1:
```javascript
.constant('USER_ROLES', {
  all: '*',
  admin: 'admin',
  editor: 'editor',
  guest: 'guest'
})
```
Example 2:
```javascript
angular.module('app')
  .constant('AccessLevels', {
    anon: 0,
    user: 1
  });
```

#### `AUTH_EVENTS`
```javascript
.constant('AUTH_EVENTS', {
  loginSuccess: 'auth-login-success',
  loginFailed: 'auth-login-failed',
  logoutSuccess: 'auth-logout-success',
  sessionTimeout: 'auth-session-timeout',
  notAuthenticated: 'auth-not-authenticated',
  notAuthorized: 'auth-not-authorized'
})
```

### Create the `AuthService`
Example 1:
```javascript
.factory('AuthService', function ($http, Session) {
  var authService = {};
 
  authService.login = function (credentials) {
    return $http
      .post('/login', credentials)
      .then(function (res) {
        Session.create(res.data.id, res.data.user.id,
                       res.data.user.role);
        return res.data.user;
      });
  };
 
  authService.isAuthenticated = function () {
    return !!Session.userId;
  };
 
  authService.isAuthorized = function (authorizedRoles) {
    if (!angular.isArray(authorizedRoles)) {
      authorizedRoles = [authorizedRoles];
    }
    return (authService.isAuthenticated() &&
      authorizedRoles.indexOf(Session.userRole) !== -1);
  };
 
  return authService;
})
```
Example 2:
```javascript
angular.module('app')
  .factory('Auth', function($http, LocalService, AccessLevels) {
    function checkTokenStatus(token) {
      $http.get('/auth/token_status?token=' + token);
    }

    var token = LocalService.get('auth_token');

    if (token) {
      token = angular.fromJson(LocalService.get('auth_token')).token;
      checkTokenStatus(token);
    }

    return {
      authorize: function(access) {
        if (access === AccessLevels.user) {
          return this.isAuthenticated();
        } else {
          return true;
        }
      },
      isAuthenticated: function() {
        return LocalService.get('auth_token');
      },
      login: function(credentials) {
        var login = $http.post('/auth/authenticate', credentials);
        login.success(function(result) {
          LocalService.set('auth_token', JSON.stringify(result));
        });
        return login;
      },
      logout: function() {
        // The backend doesn't care about logouts, delete the token and you're good to go.
        LocalService.unset('auth_token');
      },
      register: function(formData) {
        LocalService.unset('auth_token');
        var register = $http.post('/auth/register', formData);
        register.success(function(result) {
          LocalService.set('auth_token', JSON.stringify(result));
        });
        return register;
      }
    };
  })
```

### Add a service to access Local Storage
Create one or simply use `auth0/angular-storage`.

Expample 1:
```javascript
angular.module('app')
  .factory('LocalService', function() {
    return {
      get: function(key) {
        return localStorage.getItem(key);
      },
      set: function(key, val) {
        return localStorage.setItem(key, val);
      },
      unset: function(key) {
        return localStorage.removeItem(key);
      }
    };
  });
```

### Wrap `User` data in service
#### Option 1: Use a `Session` service
```javascript
.service('Session', function () {
  this.create = function (sessionId, userId, userRole) {
    this.id = sessionId;
    this.userId = userId;
    this.userRole = userRole;
  };
  this.destroy = function () {
    this.id = null;
    this.userId = null;
    this.userRole = null;
  };
})
```
#### Option 2: read `User` data from token
```javascript
angular.module('app')
  .factory('CurrentUser', function(LocalService) {
    return {
      user: function() {
        if (LocalService.get('auth_token')) {
          return angular.fromJson(LocalService.get('auth_token')).user;
        } else {
          return {};
        }
      }
    };
  });
```

### Store global data in `AppCtrl`
```html
// layout/application.html.erb
<body ng-controller="ApplicationController">
  ...
</body>
```
```javascript
// core/app.controller.js
.controller('ApplicationController', function ($scope,
                                               USER_ROLES,
                                               AuthService) {
  $scope.currentUser = null;
  $scope.userRoles = USER_ROLES;
  $scope.isAuthorized = AuthService.isAuthorized;
 
  $scope.setCurrentUser = function (user) {
    $scope.currentUser = user;
  };
})
```

### Access control
#### Restrict element visibility
```html
<div ng-if="currentUser">Welcome, {{ currentUser.name }}</div>

<div ng-if="isAuthorized(userRoles.admin)">You're admin.</div>

<div ng-switch on="currentUser.role">
  <div ng-switch-when="userRoles.admin">You're admin.</div>
  <div ng-switch-when="userRoles.editor">You're editor.</div>
  <div ng-switch-default>You're something else.</div>
</div>
```

#### Restrict page access

##### Specify page `authorizedRoles`

Example 1:
```javascript
.config(function ($stateProvider, USER_ROLES) {
  $stateProvider.state('dashboard', {
    url: '/dashboard',
    templateUrl: 'dashboard/index.html',
    data: {
      authorizedRoles: [USER_ROLES.admin, USER_ROLES.editor]
    }
  });
})
```
Example 2:
```javascript
angular.module('app')
  .config(function($stateProvider, $urlRouterProvider, AccessLevels) {

    $stateProvider
      .state('anon', {
        abstract: true,
        template: '<ui-view/>',
        data: {
          access: AccessLevels.anon
        }
      })
```

##### Watch page changes
Watch page change by listening `$onStateChanged` event. If user roles doesn't match page's access level, redirect to default page (home).
```javascript
.run(function ($rootScope, AUTH_EVENTS, AuthService) {
  $rootScope.$on('$stateChangeStart', function (event, next) {
    var authorizedRoles = next.data.authorizedRoles;
    if (!AuthService.isAuthorized(authorizedRoles)) {
      event.preventDefault();
      if (AuthService.isAuthenticated()) {
        // user is not allowed
        $rootScope.$broadcast(AUTH_EVENTS.notAuthorized);
      } else {
        // user is not logged in
        $rootScope.$broadcast(AUTH_EVENTS.notAuthenticated);
      }
    }
  });
})
```
Example 2:
```javascript
angular.module('app', ['ui.bootstrap', 'ui.router', 'ngMessages'])
  .run(function($rootScope, $state, Auth) {
    $rootScope.$on('$stateChangeStart', function(event, toState, toParams, fromState, fromParams) {
      if (!Auth.authorize(toState.data.access)) {
        event.preventDefault();

        $state.go('anon.login');
      }
    });
  });
```

### Intercept http requests & responses
Intercept http requests to automatically add user token to requests, and response to automatically handle `unauthorized` and `forbidden` errors.

For adding token, implement it myself (see example 2) or use package `auth0/angular-jwt`.

Example 1:
```javascript
.config(function ($httpProvider) {
  $httpProvider.interceptors.push([
    '$injector',
    function ($injector) {
      return $injector.get('AuthInterceptor');
    }
  ]);
})

.factory('AuthInterceptor', function ($rootScope, $q,
                                      AUTH_EVENTS) {
  return {
    responseError: function (response) { 
      $rootScope.$broadcast({
        401: AUTH_EVENTS.notAuthenticated,
        403: AUTH_EVENTS.notAuthorized,
        419: AUTH_EVENTS.sessionTimeout,
        440: AUTH_EVENTS.sessionTimeout
      }[response.status], response);
      return $q.reject(response);
    }
  };
})
```
Example 2:
```javascript
  .factory('AuthInterceptor', function($q, $injector) {
    var LocalService = $injector.get('LocalService');

    return {
      request: function(config) {
        var token;
        if (LocalService.get('auth_token')) {
          token = angular.fromJson(LocalService.get('auth_token')).token;
        }
        if (token) {
          config.headers.Authorization = 'Bearer ' + token;
        }
        return config;
      },
      responseError: function(response) {
        if (response.status === 401 || response.status === 403) {
          LocalService.unset('auth_token');
          $injector.get('$state').go('anon.login');
        }
        return $q.reject(response);
      }
    };
  })
  .config(function($httpProvider) {
    $httpProvider.interceptors.push('AuthInterceptor');
  });
```

### Create a `loginDialog` directive
```javascript
.directive('loginDialog', function (AUTH_EVENTS) {
  return {
    restrict: 'A',
    template: '<div ng-if="visible"
                    ng-include="\'login-form.html\'">',
    link: function (scope) {
      var showDialog = function () {
        scope.visible = true;
      };
  
      scope.visible = false;
      scope.$on(AUTH_EVENTS.notAuthenticated, showDialog);
      scope.$on(AUTH_EVENTS.sessionTimeout, showDialog)
    }
  };
})
```

### Add routes for user pages
