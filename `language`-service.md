- what are the responsabilities of that service ?
- what are they not ?

### Responsibilities
#### Provide all available languages
```javascript
lang.all() //=> [<Language: code: 'cmn'>, ... ]

var code = $scope.language;
lang(code).components;
lang(code).component('lemma').templateUrl; //=> 'lang/cmn/templates/lemma.html'
lang(code).name; //=> 'Mandarin'
lang(code).defaultRepresentation; //=> {script: 'Hans', orthographyName: 'simplified'}
lang(code).settings; //=> cmnSettings
```
