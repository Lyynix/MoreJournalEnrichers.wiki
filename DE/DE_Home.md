# Was mach More Journal Enrichers?
More Journal Enrichers erweitert die Foundry-interne Journal-Enricher-Funktion um einige nützliche Erweiterungen.

### Was ist ein Journal Enricher?
FoundryVTT bietet die Möglichkeit im Journal automatisiert Änderungen vorzunehmen. Foundry selbst bietet die Verlinkung von Elementen an. Diese werden automatisch angelegt, wenn man ein Element mit Drag-and-Drop in ein Journal zieht. Eingefügt wird dann zum Beispiel ``@UUID[Scene.uEthTdrT7ADjIcvx]``.

Wenn du das [DSA5 System](https://github.com/Plushtoast/dsa5-foundryVTT) verwendest kennst du vielleicht noch weitere Journal Enricher, die dort eingebaut wurden:
- ``@Rq[Sinnesschärfe 0]``, um eine Probe anzufordern
- ``@PostChat[Hallo Welt]``, um einen Text zu erstellen, der per Klick im Chat gepostet wird
- ``@Info[uEthTdrT7ADjIcvx]``, zum visualisieren von Informations items

More Journal Enrichers bietet eine Reihe von weiteren Enrichern, die du bei der Planung deiner Sessions oder beim Schreiben von Abenteuern verwenden kannst.

## Was finde ich hier im Wiki?
Hier im Wiki findest du eine Auflistung aller hinzugefügten Journal Enricher und jeweils eine Anleitung zur Verwendung.

- `@ToC` und `@ToC[journalID]` [Wikieintrag](DE_Enricher_ToC):\
  Dieser Journal Enricher fügt ein interaktives Inhaltsverzeichnis in die Journalseite ein.
- `@SceneMenu[szenenID1 szenenID2 ...]` [Wikieintrag](DE_Enricher_SceneMenu):\
  Dieser Journal Enricher fügt eine Szenenliste ins Journal ein, zusammen mit dazugehörigen Funktionen.
- `@InlineScene[sceneID]{alias}` [Wikieintrag](DE_Enricher_InlineScene):\
  Dieser Journal Enricher fügt eine Referenz zu einer Szene in die Zeile ein, zusammen mit den Funktionen von `@SceneMenu`.
- `@PlaylistMenu[playlistID1 playlistID2 ...]` [Wikieintrag](DE_Enricher_PlaylistMenu):\
  Dieser Journal Enricher fügt eine Liste an Playlists ins Journal ein, zusammen mit dazugehörigen Funktionen.
- `@Playlist[playlistID]{alias}` [Wikieintrag](DE_Enricher_Playlist):\
  Dieser Journal Enricher fügt eine Steuerung für eine Playlist in eine Zeile ein.
- `@Chat{text}` [wiki page](Enricher_Whisper):\
  Dieser Journal Enricher fügt einen Text ein, den man per click im Chat an alle anderen Spieler senden kann.
- `@Whisper{text}` [wiki page](Enricher_Whisper):\
  Dieser Journal Enricher fügt einen Text ein, den man per click an einen anderen Spieler flüstern kann.

Es gibt außerdem noch einige Journal Enricher, die nur in bestimmten Spielsystemen funktionieren. Diese werden automatisch deaktiviert wenn ein anderes System ausgewählt ist.

- `@Character[acteurID]` [Wikieintrag](DE_Enricher_Character):\
  System: `dnd5e`, `pf2e`\
  Dieser Journal Enricher erstellt eine zusammengefasste Version des Charakterbogens.
