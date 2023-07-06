# Inhaltsverzeichnis
## Enricher
``@ToC``\
``@ToC[journalID]``\
``@ToC{größe}``\
``@ToC[journalID]{größe}``

## Verwendung
Das Schreiben von ``@ToC``(Table of Contents) in eine Journalseite fügt ein verlinktes Inhaltsverzeichnis der Seiten im Journal ein. Die Ebene der Journalseite wird zu Größe und Einrückung des Links übersetzt, sodass eine Hierarchie entsteht

``@Toc[journalID]`` macht prinzipiell dasselbe, referenziert aber die Seiten eines zweiten Journals.

Wird eine größe in `{}` angegeben, ändert sich die Schriftgröße in fünf Schritten:\
`big`, `bigger`, `medium`, `smaller`, `small`

## Geplante Änderungen
Geplant ist, die seiteninternen Überschriften ebenfalls im Inhaltsverzeichnis wiederzugeben.