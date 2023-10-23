# Compendium Packs
## How to identify a compendium pack
A compendium pack can be referenced by the Name it has.
If you take a look at the "Compendium Packs" tab on the right sidebar in your Foundry world, every compendium pack has its name written in the center of the element.

If there are multiple packs that have the same name (this can happen since the name isn't unique) you need to add the module/system ID of the compendium pack.

This ID can be found in the same tab of the right sidebar. Each pack has its module/system ID written in the lower left of the element.

![LMJE-CompendiumPacksExplanation](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/e8b72885-1f3c-42d4-898c-89aa211856b5)

As an example, if you want to reference the Monster pack from the dnd5e system, you would have to write `@CompendiumInline[Monsters (SRD)]` to reference it. If there are multiple packs called "Monsters (SRD)" in your world, the enricher would need the addition of the system id: `@CompendiumInline[Monsters (SRD)](dnd5e)`

## Inline Compendium
### Enricher
``@CompendiumInline[compendiumID]``\
``@CompendiumInline[compendiumID]{alias}``
``@CompendiumInline[compendiumID](moduleID)``\
``@CompendiumInline[compendiumID](moduleID){alias}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/03c60197-a7ac-43aa-8076-fc27c2533abe)

### Usage
You can use the `@CompendiumInline` enricher to insert an inline reference into your journal. 

For the ``(moduleID)``, please read ["How to identify a compendium pack"](#how-to-identify-a-compendium-pack)

If you add `{alias}` with an alternative name for your scene, that name will overwrite the text inside the insertion.

## Full Compendium
### Enricher
``@CompendiumFull[compendiumID]``\
``@CompendiumFull[compendiumID]{alias}``
``@CompendiumFull[compendiumID](moduleID)``\
``@CompendiumFull[compendiumID](moduleID){alias}``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/3f517e5d-86fd-499c-9e10-0bb0ffd32757)

### Usage
You can use the `@CompendiumFull` enricher to insert a reference to a compendium pack. This reference will have all the functionality as the `@CompendiumInline` enricher and additionally lists all the items inside of the compendium. These items will also be linked for easy access.

For the ``(moduleID)``, please read ["How to identify a compendium pack"](#how-to-identify-a-compendium-pack)

If you add `{alias}` with an alternative name for your scene, that name will overwrite the title of the enricher.

