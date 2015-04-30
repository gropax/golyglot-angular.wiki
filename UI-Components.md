### UI Components
#### `newFormModalButton`
```html
<!-- Use: -->
<div gg-new-form-modal-button lang-code="langCode" form="lexicalEntry.lemma"></div>
```
```javascript
// Controller
$scope.openModal = function() {
    $rootScope.$broadcast('new:form:modal:button:clicked', {
        langCode: $scope.langCode,
        form: $scope.form
    });
};
```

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

#### `newFormForm`
```html
<!-- Use: -->
<div gg-new-form-form lang-code="langCode" on-success="callback()"></div>
```
```javascript
// Controller

// Empty fields before modal open
$scope.$on('new:form:modal:before:open', function() {
    // @todo Clear fields
});

// Check form validity each time fields are edited
$scope.$on('form:fields:modified', function() {
    $scope.valid = formIsValid(); 
});

$scope.submit = function() {
    if ($scope.valid) {
        // @todo POST form
    }
};

function formIsValid() {
    // @todo Check is form is valid
}
```
