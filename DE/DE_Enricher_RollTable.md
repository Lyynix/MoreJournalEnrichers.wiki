# RollTables
## RollTable Menu
### Enricher
``@RollTableMenu[rolltableID1; rolltableID2; ...]``\
``@RollTableMenu[rolltableID1; rolltableID2; ...]{label}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/cabac547-5830-4851-8d5c-0d3017101065)

### Verwendung
Der `@RollTableMenu` Journal Enricher fügt eine Liste an RollTable Einträgen in das Journal ein. Es werden Buttons zum Würfeln und Bearbeiten der Würfeltabellen eingefügt.

Es können unbegrenzt viele Würfeltabellen eingefügt werden. Erstmal muss der Befehl aber ohne Zeilenumbrüche geschrieben werden, weil Foundry einen mehrzeiligen Befehl nicht als validen Input erkennt. Automatische Zeilenumbrüche funktionieren.

Beispielsweise würde dieser Text als Enricher erkannt werden und zu einer Liste mit 3 Einträgen umgewandelt werden.
```
@RollTableMenu[Name einer Würfeltabelle; kreNpzlbgvHR5MDJ; RollTable.YSaTsSZr58Nd75UE]
```
Dieser Text würde allerdings **nicht** umgewandelt werden:
```
@RollTableMenu[
    Name einer Würfeltabelle; 
    kreNpzlbgvHR5MDJ; 
    RollTable.YSaTsSZr58Nd75UE;
]
```

## Inline RollTable
### Enricher
``@RollTableInline[rolltableID]``\
``@RollTableInline[rolltableID]{alias}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/69df1b70-bbf9-46a7-91cb-7a120387eeb5)

### Verwendung
Der `@RollTableInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

## Full RollTable
### Enricher
``@RollTableFull[rolltableID]``\
``@RollTableFull[rolltableID]{alias}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/a1e6377f-b38b-4715-be57-64a61f163888)

### Verwendung
Der `@RollTableFull` Journal Enricher fügt eine Referenz in dem Journal ein. Die Referenz hat alle Funktionen des `@RollTableInline` Enrichers, und listet zusätzlich alle möglichen Ergebnisse, deren Würfel-Range und die Formel der Würfeltabelle auf.

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

