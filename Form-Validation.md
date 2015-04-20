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



