# Playlist
## Playlist Menu
### Enricher
`@PlaylistMenu[playlistID1; playlistID2; ...]`
`@PlaylistMenu[playlistID1; playlistID2; ...]{alias}`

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

### Usage
You can use the `@PlaylistInline` enricher to insert an inline controller for a playlist into your journal. 

If you add `{alias}` with an alternative name for your playlist, that name will overwrite the text inside the insertion.
