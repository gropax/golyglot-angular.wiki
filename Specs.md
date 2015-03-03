## Data
### Chinese

#### Database
Different Data Objects:

```
LanguagePattern:
————————————————
simplified : String
traditional : String[]   (??)
pinyin : String
```

```
GrammaticalCategories <<enum>>
——————————————————————————————
Noun
Pronoun
Verb
ModalVerb   (?)
Adjective
Adverb
Conjuctions
MeasureWord
Preposition
Particle
Affixe   (?)
NumberWord   (?)
Interjection   (?)
Onomatopoeia   (?)
```
This list of categories can be refine to a finer level if necessary.

```
GrammaticalRelations <<enum>>
—————————————————————————————
Noun <-> MeasureWord  [n-n]
Verb <-> MeasureWord  [n-n]   (?)
```

### JSON Objects
LanguagePattern:
```
{

}
```