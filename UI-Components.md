### UI Components
#### `newFormModal`
```html
<!-- Use: -->
<div gg-new-form-modal></div>
```
```javascript
// Controller
$scope.$on('new:form:modal:button:clicked', function(params) {
    // Get `langCode` and `form` from params and make them available in template.
    $scope.langCode = params.langCode;
    $scope.form = params.form;
})
```

Display an empty `newFormForm` on open to allow the user to create a new `Form`.

$on: `new:form:modal:button:clicked`, form  =>  display modal ; set form ; $scope.broadcast `empty:form`

#### `newFormModalButton`
ng-click  =>  $rootScope.$broadcast `new:form:modal:button:clicked`, form