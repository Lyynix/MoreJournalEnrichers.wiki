# Scenes
## Scene Menu
### Enricher
``@SceneMenu[sceneID1; sceneID2; ...]``\
``@SceneMenu[sceneID1; sceneID2; ...]{label}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/5ae6e0ef-f45a-4861-8892-d0884be11c35)

### Usage
You can use the SceneMenu enricher to insert a list of scenes into your journal. There will be buttons on the right of the list for each scene, where you can view, activate, edit the scene and toggle whether the scene is visible in the navigation bar.

There can be as many scenes as you wish, however for now the enricher does not recognize multiline as a valid input.
Automatic line breaks work normally.\
As an example, this text would be converted into a menu with 3 entries:
```
@SceneMenu[Name of a scene; kreNpzlbgvHR5MDJ; Scene.YSaTsSZr58Nd75UE]
```
This text would **not** be converted:
```
@SceneMenu[
    Name of a scene; 
    kreNpzlbgvHR5MDJ; 
    Scene.YSaTsSZr58Nd75UE;
]
```

## Inline Scene
### Enricher
``@SceneInline[sceneID]``\
``@SceneInline[sceneID]{alias}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/b01528e3-7517-4cf2-988d-de1db0262d58)

### Usage
You can use the `@SceneInline` enricher to insert an inline reference into your journal. 

If you add `{alias}` with an alternative name for your scene, that name will overwrite the text inside the insertion.

## Full Scene
### Enricher
``@SceneFull[sceneID]``\
``@SceneFull[sceneID]{alias}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/6f3441e1-e091-44b7-b26e-a9e7a0061210)

### Usage
You can use the `@SceneFull` enricher to insert a reference to a scene. This reference will have all the functionality as the `@SceneInline` enricher and additionally shows a preview of the scenes background.

If you add `{alias}` with an alternative name for your scene, that name will overwrite the title of the enricher.

