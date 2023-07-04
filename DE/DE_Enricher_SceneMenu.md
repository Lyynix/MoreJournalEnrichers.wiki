# Szenenmenü
## Enricher
``@SceneMenu[sceneID1 sceneID2 ...]``

## Verwendung
Der Szenenmenü-Enricher kann verwendet werden, um eine Liste an Szenen in ein Journal einzufügen. Für jede Szene werden auf der rechten Seite auch Buttons eingefügt. Diese können per Klick die Szene anzeigen oder aktivieren, das Konfigurationsmenü aufrufen oder die Sichtbarkeit in der Navigationsleiste umschalten.

![Beispielhaftes Bild für das Szenenmenü](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/e84823ef-033b-4dc8-bd7c-4ef7d64472e2)

Es können beliebig viele Szenen eingefügt werden, jedoch muss der Befehl einzeilig sein, da der Enricher mehrzeilige Befehle nicht erkennt.\
Zum Beispiel würde dieser Text zu einem Szenenmenü konvertiert werden:
```
@SceneMenu[uEthTdrN7AYjIcvx kreNpzlbgvHR5MDJ YSaTsSZr58Nd75UE]
```
Dieser Text würde aber nicht konvertiert werden:
```
@SceneMenu[
    uEthTdrN7AYjIcvx 
    kreNpzlbgvHR5MDJ 
    YSaTsSZr58Nd75UE
]
```

## Geplante Änderungen
Es ist geplant die mehrzeilige Eingabe irgendwie möglich zu machen.
