# What is More Journal Enrichers?
More Journal Enrichers extends the Foundry internal Journal Enricher functionality with some useful automations.

### What is a Journal Enricher?
FoundryVTT offeres the possibility to create automatic changes to Journal entries. Foundry itself only uses this functionality to create links to resources in your world.

You might have used that when dragging Items/Actors/Scenes/... into a journal page. Foundry adds the ``@UUID[Scene.uEthTdrT7ADjIcvx]`` Journal Enricher, which renders as a clickable and draggable box.

More Journal Enrichers adds a bunch of further automations, which you can use while planning a session or writing your adventure.

## What can i find in this wiki?
In this wiki you can find a complete list of all Journal Enrichers that got added by the module. In the corresponding wiki page you can also find explanations on how to use the Journal Enricher and what its possible limits are.

- `@ToC` und `@ToC[journalID]` [wiki page](Enricher_ToC):\
  This Journal Enricher adds an interactive table of contents to the journal page.
- `@SceneMenu[sceneID1 sceneID2 ...]` [wiki page](Enricher_SceneMenu):\
  This Journal Enricher adds a list of scenes and a set of buttons for each scene, like view and activate the scene.
- `@InlineScene[sceneID]{alias}` [wiki page](Enricher_InlineScene):\
  This Journal Enricher inserts an inline scene reference, with the interactions from `@SceneMenu`.
- `@PlaylistMenu[playlistID1 playlistID2 ...]` [wiki page](Enricher_PlaylistMenu):\
  This Journal Enricher adds a list of playlists and a set of buttons for each playlist, like play and skip.
- `@Playlist[playlistID]{alias}` [wiki page](Enricher_Playlist):\
  This Journal Enricher inserts an inline playlist controller.
- `@Chat{text}` [wiki page](Enricher_Whisper):\
  This Journal Enricher inserts text, that can be posted in chat to all other players.
- `@Whisper{text}` [wiki page](Enricher_Whisper):\
  This Journal Enricher inserts text, that can be whispered to another player.

There are also some System specific Journal Enrichers, that only work in the game system they are made for (and will automatically deactivate when in another system)

- `@Character[actorID]` [wiki page](Enricher_Character):\
  Systems: `dnd5e`, `pf2e`\
  This Journal Enricher creates a summed up version of an actor.

