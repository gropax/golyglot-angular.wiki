# Implememtation procedure

## Server side


## Client side

### Create `login` component
#### Create `login` form
```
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

#### Create `loginCtrl`

### Create a constant to store access levels

### Add routes for user pages

### Specify access levels for each route

### Listen to `$onStateChanged` and verify access level
Watch page change by listening `$onStateChanged` event. If user roles doesn't match page's access level, redirect to default page (home).