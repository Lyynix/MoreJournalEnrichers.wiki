# RollTables
## RollTable Menu
### Enricher
``@RollTableMenu[rolltableID1; rolltableID2; ...]``\
``@RollTableMenu[rolltableID1; rolltableID2; ...]{label}``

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

### Verwendung
Der `@RollTableInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

## Full RollTable
### Enricher
``@RollTableFull[rolltableID]``\
``@RollTableFull[rolltableID]{alias}``

### Verwendung
Der `@RollTableFull` Journal Enricher fügt eine Referenz in dem Journal ein. Die Referenz hat alle Funktionen des `@RollTableInline` Enrichers, und listet zusätzlich alle möglichen Ergebnisse, deren Würfel-Range und die Formel der Würfeltabelle auf.

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

