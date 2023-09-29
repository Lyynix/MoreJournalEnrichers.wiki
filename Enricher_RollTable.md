# RollTables
## RollTable Menu
### Enricher
``@RollTableMenu[rolltableID1; rolltableID2; ...]``\
``@RollTableMenu[rolltableID1; rolltableID2; ...]{label}``

### Usage
You can use the RollTableMenu enricher to insert a list of rolltables into your journal. There will be buttons on the right of the list for each rolltable, where you can draw a result from the rolltable and open the configuration.

There can be as many rolltables as you wish, however for now the enricher does not recognize multiline as a valid input.
Automatic line breaks work normally.\
As an example, this text would be converted into a menu with 3 entries:
```
@RollTableMenu[Name of a rolltable; kreNpzlbgvHR5MDJ; RollTable.YSaTsSZr58Nd75UE]
```
This text would **not** be converted:
```
@RollTableMenu[
    Name of a rolltable; 
    kreNpzlbgvHR5MDJ; 
    RollTable.YSaTsSZr58Nd75UE;
]
```

## Inline RollTable
### Enricher
``@RollTableInline[rolltableID]``\
``@RollTableInline[rolltableID]{alias}``

### Usage
You can use the `@RollTableInline` enricher to insert an inline reference into your journal. 

If you add `{alias}` with an alternative name for your scene, that name will overwrite the text inside the insertion.

## Full RollTable
### Enricher
``@RollTableFull[rolltableID]``\
``@RollTableFull[rolltableID]{alias}``

### Usage
You can use the `@RollTableFull` enricher to insert a reference to a rolltable. This reference will have all the functionality as the `@RollTableInline` enricher and additionally lists all the possible results, their range and the formula of the rolltable.

If you add `{alias}` with an alternative name for your scene, that name will overwrite the title of the enricher.

