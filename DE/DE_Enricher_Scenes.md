# Scenes
## Scene Menu
### Enricher
``@SceneMenu[sceneID1; sceneID2; ...]``\
``@SceneMenu[sceneID1; sceneID2; ...]{label}``

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/5ae6e0ef-f45a-4861-8892-d0884be11c35)

### Verwendung
Der `@SceneMenu` Journal Enricher fügt eine Liste an Szenen in das Journal ein. Es werden Buttons zum Anzeigen, Aktivieren, Bearbeiten und zum Anzeigen in der Navigationsleiste eingefügt.

Es können unbegrenzt viele Szenen eingefügt werden. Erstmal muss der Befehl aber ohne Zeilenumbrüche geschrieben werden, weil Foundry einen mehrzeiligen Befehl nicht als validen Input erkennt. Automatische Zeilenumbrüche funktionieren.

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

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/b01528e3-7517-4cf2-988d-de1db0262d58)

### Verwendung
Der `@SceneInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

## Full Scene
### Enricher
``@SceneFull[sceneID]``\
``@SceneFull[sceneID]{alias}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/6f3441e1-e091-44b7-b26e-a9e7a0061210)

### Verwendung
Der `@SceneFull` Journal Enricher fügt eine Referenz in dem Journal ein. Die Referenz hat alle Funktionen des `@SceneInline` Enrichers, und zeigt zusätzlich den Hintergrund der Szene an.

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.

