# Playlist Menu
## Enricher
`@PlaylistMenu[playlistID1 playlistID2 ...]`

## Usage
You can use the PlaylistMenu enricher to insert a list of playlists into your journal. There will be buttons on the right of the list for each playlist, where you can play the next sound, skip the sound and edit the playlist.

![Example image of the playlist menu](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/74683b10-8b9c-4141-ab99-54c9877ffd66)

There can be as many playlists as you wish, however for now the enricher does not recognize multiline as a valid input.
As an example, this text would be converted into a menu with 3 entries:
```
@PlaylistMenu[uEthTdrN7AYjIcvx kreNpzlbgvHR5MDJ YSaTsSZr58Nd75UE]
```
This text would not be converted:
```
@PlaylistMenu[
    uEthTdrN7AYjIcvx 
    kreNpzlbgvHR5MDJ 
    YSaTsSZr58Nd75UE
]
```

## Planned Changes
I plan on changing the regex, so that multiline is supported in some way.
