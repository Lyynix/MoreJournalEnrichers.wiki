# Scene Menu
## Enricher
``@SceneMenu[sceneID1 sceneID2 ...]``

## Usage
You can use the SceneMenu enricher to insert a list of scenes into your journal. There will be buttons on the right of the list for each scene, where you can view, activate, edit the scene and toggle whether the scene is visible in the navigation bar.

![Example image of the scene menu](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/e84823ef-033b-4dc8-bd7c-4ef7d64472e2)

There can be as many scenes as you wish, however for now the enricher does not recognize multiline as a valid input.
As an example, this text would be converted into a menu with 3 entries:
```
@SceneMenu[uEthTdrN7AYjIcvx kreNpzlbgvHR5MDJ YSaTsSZr58Nd75UE]
```
This text would not be converted:
```
@SceneMenu[
    uEthTdrN7AYjIcvx 
    kreNpzlbgvHR5MDJ 
    YSaTsSZr58Nd75UE
]
```

## Planned Changes
I plan on changing the regex, so that multiline is supported in some way.
