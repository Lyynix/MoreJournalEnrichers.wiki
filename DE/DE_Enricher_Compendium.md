# Kompendien
## Wie verlinke ich ein Kompendium
Ein Kompendium kann mit dem Namen verlinkt werden. Wenn du dir den "Kompendium-Pakete"-Tab auf der rechten Seite anschaust, kannst du bei jedem Kompendium der Name mittig entdecken.

Wenn es mehrere Kompendien mit demselben Namen gibt, muss zusätzlich die Modul-/System-ID des Kompendiums angegeben werden (das kann vorkommen, weil der Name nicht einzigartig sein muss).

Diese ID kann im selben Tab auf der rechten Seite gefunden werden. Bei den Elementen, bei denen mittig der Name steht, steht links unten auch die Modul-/System-ID.

![LMJE-CompendiumPacksExplanation](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/6db40db6-af50-46c1-9e71-76628d5b8427)

Beispiel: Wenn du das Monster Kompendium aus dem dnd5e System verlinken willst, würdest du `@CompendiumInline[Monsters (SRD)]` schreiben. Gäbe es noch ein anderes Kompendium mit dem Namen "Monsters(SRD)" in deiner Welt müsstest du zusätzlich noch die System-ID angeben: `@CompendiumInline[Monsters (SRD)](dnd5e)`

## Inline Compendium
### Enricher
``@CompendiumInline[compendiumID]``\
``@CompendiumInline[compendiumID]{alias}``
``@CompendiumInline[compendiumID](modulID)``\
``@CompendiumInline[compendiumID](modulID){alias}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/03c60197-a7ac-43aa-8076-fc27c2533abe)

### Verwendung
Der `@CompendiumInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Bei Fragen zur `(modulID)` lies bitte den Abschnitt ["Wie verlinke ich ein Kompendium"](#wie-verlinke-ich-ein-kompendium)

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

## Full Compendium
### Enricher
``@CompendiumFull[compendiumID]``\
``@CompendiumFull[compendiumID]{alias}``
``@CompendiumFull[compendiumID](modulID)``\
``@CompendiumFull[compendiumID](modulID){alias}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/3f517e5d-86fd-499c-9e10-0bb0ffd32757)

### Verwendung
Der `@CompendiumFull` Journal Enricher fügt eine Referenz in dem Journal ein. Die Referenz hat alle Funktionen des `@CompendiumInline` Enrichers, und listet zusätzlich alle Einträge des Kompendiums auf. Die Einträge sind außerdem für einfachen Zugang mit den Dokumenten verlinkt.

Bei Fragen zur `(modulID)` lies bitte den Abschnitt ["Wie verlinke ich ein Kompendium"](#wie-verlinke-ich-ein-kompendium)

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

