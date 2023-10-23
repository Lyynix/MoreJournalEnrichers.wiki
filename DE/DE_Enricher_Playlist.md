# Playlist
## Playlist Menu
### Enricher
`@PlaylistMenu[playlistID1; playlistID2; ...]`
`@PlaylistMenu[playlistID1; playlistID2; ...]{alias}`

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/6a4e706f-d881-4b93-850d-dd02ff3617c0)

### Verwendung
Der `@PlaylistMenu` Journal Enricher fügt eine Liste an RollTable Einträgen in das Journal ein. Es werden Buttons zum Würfeln und Bearbeiten der Würfeltabellen eingefügt.

Es können unbegrenzt viele Würfeltabellen eingefügt werden. Erstmal muss der Befehl aber ohne Zeilenumbrüche geschrieben werden, weil Foundry einen mehrzeiligen Befehl nicht als validen Input erkennt. Automatische Zeilenumbrüche funktionieren.

Beispielsweise würde dieser Text als Enricher erkannt werden und zu einer Liste mit 3 Einträgen umgewandelt werden.
```
@PlaylistMenu[Name einer Playlist; kreNpzlbgvHR5MDJ; Playlist.YSaTsSZr58Nd75UE]
```
Dieser Text würde allerdings **nicht** umgewandelt werden:
```
@PlaylistMenu[
    Name einer Playlist; 
    kreNpzlbgvHR5MDJ; 
    Playlist.YSaTsSZr58Nd75UE
]
```
## Inline Playlist
### Enricher
`@PlaylistInline[playlistID]`\
`@PlaylistInline[playlistID]{alias}`

### Bild
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/63eeced1-5cad-4dd7-a1ed-ae934d423430)

### Verwendung
Der `@PlaylistInline` Journal Enricher fügt eine Inline-Verlinkung zu einem Journal ein

Wenn du einen `{alias}` an den Enricher anhängst, wird der Name in der Verlinkung durch das Alias ersetzt.
