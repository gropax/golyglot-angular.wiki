### UI Components
#### `newFormModal`
Display an empty `newFormForm` on open to allow the user to create a new `Form`.

$on: `new:form:modal:button:clicked`, form  =>  display modal ; set form ; $scope.broadcast `empty:form`

#### `newFormModalButton`
ng-click  =>  $rootScope.$broadcast `new:form:modal:button:clicked`, form