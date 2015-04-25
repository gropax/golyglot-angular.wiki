- what are the responsabilities of that service ?
- what are they not ?

### Responsibilities
#### Provide all available languages
```javascript
lang.all() //=> [<Language: code: 'cmn'>, ... ]

var code = $scope.language;
var language = lang(code); //=> <Language: code: 'cmn'>

language.components;
language.component('lemma').templateUrl; //=> 'lang/cmn/templates/lemma.html'
language.name; //=> 'Mandarin'
language.defaultRepresentation; //=> {script: 'Hans', orthographyName: 'simplified'}
language.settings; //=> cmnSettings
```

### Registering a new Language
```javascript
langProvider.language('cmn', 'Mandarin')
    .defaultRepresentation({
        script: 'Hans',
        orthographyName: 'simplified'
    })
    .component('lemma', {
        template: 'lang/cmn/components/lemma/template.html',
        controller: 'CmnLemmaCtrl',
    })
    // Use naming conventions to simplify declaration:
    .component('settings-panel')
    .settings('cmnSettings')
    .register();
```
