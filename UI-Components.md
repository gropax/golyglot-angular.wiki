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

    // The form should be empty when the modal is opened.
    // Send an event to the `newFormForm` to clear the fields.
    $scope.$broadcast('new:form:form:clear');

    // Open the modale
    $('#newFormModal').modal('show');
})
```

Display an empty `newFormForm` on open to allow the user to create a new `Form`.

$on: `new:form:modal:button:clicked`, form  =>  display modal ; set form ; $scope.broadcast `empty:form`

#### `newFormModalButton`
ng-click  =>  $rootScope.$broadcast `new:form:modal:button:clicked`, form