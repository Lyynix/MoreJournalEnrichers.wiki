# Scenes
## Scene Menu
### Enricher
``@SceneMenu[sceneID1; sceneID2; ...]``\
``@SceneMenu[sceneID1; sceneID2; ...]{label}``

### Verwendung
Der `@SceneMenu` Journal Enricher fügt eine Liste an RollTable Einträgen in das Journal ein. Es werden Buttons zum Würfeln und Bearbeiten der Würfeltabellen eingefügt.

Es können unbegrenzt viele Würfeltabellen eingefügt werden. Erstmal muss der Befehl aber ohne Zeilenumbrüche geschrieben werden, weil Foundry einen mehrzeiligen Befehl nicht als validen Input erkennt. Automatische Zeilenumbrüche funktionieren.

Beispielsweise würde dieser Text als Enricher erkannt werden und zu einer Liste mit 3 Einträgen umgewandelt werden.
```
@SceneMenu[Name einer Szene; kreNpzlbgvHR5MDJ; Scene.YSaTsSZr58Nd75UE]
```
Dieser Text würde allerdings **nicht** umgewandelt werden:
```
@SceneMenu[
    Name einer Szene; 
    kreNpzlbgvHR5MDJ; 
    Scene.YSaTsSZr58Nd75UE;
]
```

## Inline Scene
### Enricher
``@SceneInline[sceneID]``\
``@SceneInline[sceneID]{alias}``

### Verwendung
Der `@SceneInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

## Full Scene
### Enricher
``@SceneFull[sceneID]``\
``@SceneFull[sceneID]{alias}``

### Verwendung
Der `@SceneFull` Journal Enricher fügt eine Referenz in dem Journal ein. Die Referenz hat alle Funktionen des `@SceneInline` Enrichers, und listet zusätzlich alle möglichen Ergebnisse, deren Würfel-Range und die Formel der Würfeltabelle auf.

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

