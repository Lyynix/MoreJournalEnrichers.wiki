# Playlist
## Playlist Menu
### Enricher
`@PlaylistMenu[playlistID1; playlistID2; ...]`
`@PlaylistMenu[playlistID1; playlistID2; ...]{alias}`

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/6a4e706f-d881-4b93-850d-dd02ff3617c0)

### Usage
You can use the `@PlaylistMenu` enricher to insert a list of playlists into your journal. There will be buttons on the right of the list for each playlist, where you can play the next sound, skip the sound and edit the playlist.

There can be as many playlists as you wish, however for now the enricher does not recognize multiline as a valid input.
Automatic line breaks work normally.\
As an example, this text would be converted into a menu with 3 entries:
```
@PlaylistMenu[Name of a Playlist; kreNpzlbgvHR5MDJ; Playlist.YSaTsSZr58Nd75UE]
```
This text would **not** be converted:
```
@PlaylistMenu[
    Name of a Playlist; 
    kreNpzlbgvHR5MDJ; 
    Playlist.YSaTsSZr58Nd75UE
]
```
## Inline Playlist
### Enricher
`@PlaylistInline[playlistID]`\
`@PlaylistInline[playlistID]{alias}`

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/63eeced1-5cad-4dd7-a1ed-ae934d423430)

### Usage
You can use the `@PlaylistInline` enricher to insert an inline controller for a playlist into your journal. 

If you add `{alias}` with an alternative name for your playlist, that name will overwrite the text inside the insertion.
