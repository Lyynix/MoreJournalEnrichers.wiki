# Journal
## Variable
### Enricher
`@Var[key]`\
`@Replace[key]`

### Bild

### Verwendung
Der `@Var` Journal Enricher kann verwendet werden, um automatisch Text einzufügen.
Dazu kann der Button im Header des Texteditors mit dem "`</>`" Icon verwendet werden, um das "Platzhalter bearbeiten" Fenster zu öffnen.

Dort kann man neue Platzhalter hinzufügen, indem man ein Schlüsselwort und einen Text angibt. Wenn man im Dropdownmenü ein Schlüsselwort auswählt kann man den Platzhalter bearbeiten oder diesen löschen.

Platzhalter werden im Welt-Kontext gespeichert. Das bedeutet, dass derselbe Platzhalter nicht in verschiedenen Welten verwendet werden kann, außer man erstellt ihn in jeder Welt separat.

## Page
### Enricher
`@Page[pageID]`\
`@Page[pageID](journalID)`

### Bild

### Verwendung
Der `@Page` Journal Enricher kann verwendet werden, um den Inhalt einer Journal Seite in eine andere Seite einzufügen. Die `pageID` kann hier entweder der Name oder die ID der Seite sein, die eingefügt werden soll.

Wenn ein Name verwendet wird um eine Seite einzufügen, muss sicher gestellt sein, dass in der Welt keine weitere Seite mit demselben Namen existiert.

Dies kann umgangen werden, indem zusätzlich das Journal angegeben wird, aus dem die Seite stammt. Dies kann gemacht werden, indem der `(journalID)` Zusatz ergänzt wird. `journalID` ist hier der Name, die ID oder die UUID des Journals.

## Checkbox
### Enricher
``@Checkbox[checkboxID]``\
``@Checkbox[checkboxID]{Label}``\
``@CB[checkboxID]``\
``@CB[checkboxID]{Label}``

### Image

### Usage
Der Checkbox Enricher wird verwendet, um ein Checkbox im Journal einzufügen. Die Checkbox kann ein Label haben, das optional in geschweiften Klammern `{}` am Ende des Enrichers angefügt wird.

Die `checkboxID` kann eine Kombination aus Buchstaben und Zahlen sein, aber darf keine Leerzeichen enthalten. Die `checkboxD` wird verwendet, um den Wert zu speichern und um verschiedene Checkboxen zu verbinden. Außerdem kann der Wert der Checkbox mit dem [@IfChecked Enricher](#IfChecked) abgerufen werden.

Wenn Checkboxen durch ihre `checkboxID` verbunden sind, haben sie denselben Wert gespeichert. Sie sind entweder beide aktiv oder beide leer.\
Falls zwei verbundene Checkboxen verschiedene Werte enthalten, ist das ein Fehler. Bitte melde den Fehler und erkläre wie du zu diesem Zustand gelangt bist. Der Fehler sollte behoben werden, indem das Journal erneut geöffnet wird.

## IfChecked
### Enricher
``@IfChecked[checkboxID]{Text, der eingefügt wird}``

### Image

### Usage
Dieser Enricher kann verwendet werden, um den Wert abzurufen, der hinter einer checkboxID des `@Checkbox` Enrichers gespeichert ist. Wenn die Checkbox aktiv ist, wird der Text zwischen den geschweiften Klammern `{}` im Journal erscheinen. Wenn die Checkbox nicht aktiv ist, ist der Text nicht sichtbar.

Wenn die beiden Enricher in derselben Journalseite verwendet werden, wird der Text erscheinen/verschwinden, sobald die Checkbox aktiviert/deaktiviert wird. Wenn dieser Enricher und die Checkbox auf verschiedenen Seiten verwendet werden, wird der Text erst erscheinen/verschwinden, wenn die Seite erneut geöffnet wird.

Beachte, dass mehrere Enricher aus diesem Modul miteinander verkettet werden können. Das bedeutet, dass die Enricher so verwendet werden können: `@IfChecked[id]{@Var[Author]}` Bei aktivierter Checkbox ist das Resultat dann "Lyynix".
Note that you can chain multiple Enrichers from this module. This means, that if you write something like this: `@IfChecked[id]{@Var[Author]}` the resulting text will be "Lyynix", if the checkbox is checked. 

## ToC
### Enricher
``@ToC``\
``@ToC[journalID]``\
``@ToC(size)``\
``@ToC[journalID](size)``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/9452b125-d175-4d55-a64b-c032d5a03e31)

### Verwendung
Der ``@ToC``Enricher fügt das Journal in Form eines Inhaltsverzeichnisses mit Verlinkungen ein. Die Ebene der Journalseiten wird als Einrückung des Inhaltsverzeichnisses verwendet.

``@Toc[journalID]`` macht dasselbe, aber fügt das referenzierte Journal als Inhaltsverzeichnis ein.

Mit `()` kann die Fontgröße der Verlinkungen prozedural in 5 Schritten geändert werden:\
`big`, `bigger`, `medium`, `smaller`, `small`


## Ordered ToC
### Enricher
``@OrderedToC``\
``@OrderedToC[journalID]``\
``@OrderedToC(size)``\
``@OrderedToC[journalID](size)``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/bb7bd6f7-304d-4336-be3e-3ae34ea8b5b5)

### Verwendung
Der ``@OrderedToC``Enricher fügt das Journal in Form eines Inhaltsverzeichnisses mit Verlinkungen ein. Die Ebene der Journalseiten wird als Einrückung des Inhaltsverzeichnisses verwendet.

``@OrderedToC[journalID]`` macht dasselbe, aber fügt das referenzierte Journal als Inhaltsverzeichnis ein.

Mit `()` kann die Fontgröße der Verlinkungen prozedural in 5 Schritten geändert werden:\
`big`, `bigger`, `medium`, `smaller`, `small`
