# Playlistenmenü
## Enricher
`@PlaylistMenu[playlistID1 playlistID2 ...]`

## Verwendung
Der Playlistenmenü-Enricher kann verwendet werden, um eine Liste an Playlists in ein Journal einzufügen. Für jede Playlist werden auf der rechten Seite auch Buttons eingefügt. Diese können per Klick die den nächsten Sound abspielen, den Sound überspringen und die Playlist bearbeiten.

![Beispielhaftes Bild für das Playlistenmenü](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/f51f22b1-de7f-41f8-aed0-dc1968e0dd6d)

Es können beliebig viele Playlists eingefügt werden, jedoch muss der Befehl einzeilig sein, da der Enricher mehrzeilige Befehle nicht erkennt.\
Zum Beispiel würde dieser Text zu einem Playlistenmenü konvertiert werden:
```
@PlaylistMenu[uEthTdrN7AYjIcvx kreNpzlbgvHR5MDJ YSaTsSZr58Nd75UE]
```
Dieser Text würde aber nicht konvertiert werden:
```
@PlaylistMenu[
    uEthTdrN7AYjIcvx 
    kreNpzlbgvHR5MDJ 
    YSaTsSZr58Nd75UE
]
```

## Geplante Änderungen
Es ist geplant die mehrzeilige Eingabe irgendwie möglich zu machen.
