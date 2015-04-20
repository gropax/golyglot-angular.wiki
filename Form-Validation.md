#### Disable HTML5 form validations
Add `novalidate` to `form` tag.
```html
<form ... novalidate>
```

#### Create `input` controls
Specify `name` and `type` attributes.
```html
<input type="email" name="email" ...>
```

#### Bind model to controls
Add `ng-model` tags to `input` controls.
```html
<input ... ng-model="user.username">
```

#### Specify validation using angular directives
```html
<input ... ng-minlength="3" ng-maxlength="8">
```

#### Submit only when form is valid
```html
<!-- In Template -->
<form ... ng-submit="submitForm(userForm.$valid)">
```
```javascript
// In Controller
$scope.submitForm = function(isValid) {
    if (isValid) {
        alert('our form is amazing');
    }
};
```

#### Disabling submit when form invalid
```html
<button ... ng-disabled="userForm.$invalid">Submit</button>
```

#### Show error messages
In that example, show message if field is invalid and has been touched by user.
```html
<div class="form-group">
    <label>Name</label>
    <input type="text" name="name" class="form-control" ng-model="name" required>
    <p ng-show="userForm.name.$invalid && !userForm.name.$pristine" class="help-block">You name is required.</p>
</div>
```