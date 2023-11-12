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
