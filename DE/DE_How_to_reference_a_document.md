# Wie verlinke ich ein Dokument?
## ID
Jedes Dokument (Damit sind Szenen, Akteure, Items, Journale, ...) in einer Foundry Welt hat eine ID, welche intern verwendet wird um auf die Daten zuzugreifen.

Diese ID kann man finden, indem man das Konfigurationsmenü des Dokuments öffnet. In der obersten Leiste steht der Name des Dokuments, und daneben befindet sich ein Icon mit einer gerasterten Kugel auf einem Buch.

![Oberste Leiste](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/7ee2597a-aacb-4c6b-bfe8-f9929876b76a)

Wenn man das Icon anklickt, wird die ID in die Zwischenablage kopiert. Jetzt kann die ID mit Strg+V eingefügt werden.

## UUID
Eine weitere Möglichkeit auf ein Dokument zu verweisen ist mit der UUID. Die UUID ist eine Kombination aus der Art des Dokuments und der ID des Dokuments. Zum beispiel könnte die UUID einer Szene folgendermaßen aussehen: `Scene.szenenID` wobei die szenenID die ID ist, die man [zuvor](#id) kopieren konnte.

Eine einfache Möglichkeit an die UUID eines Dokuments zu kommen ist, das Dokument mit Drag-and-Drop in den Texteditor zu ziehen. Foundry generiert dann den entsprechenden `@UUID` enricher in den Texteditor: `@UUID[uuid]{Name des Dokuments}`

Wenn das so gemacht wurde, kann der `@UUID` Teil ausgetauscht werden, mit dem Enricher den man verwenden möchte:
`@UUID[uuid]{Name der Szene}` -> `@SceneInline[uuid]{Name der Szene}`

Bitte achte darauf, dass Dokumente aus Kompendien nur über die UUID verlinkt werden können.

## Name
Die dritte Option auf ein Dokument zu verweisen ist, dem Enricher den Namen des Dokuments zu übergeben. Diese Methode ist die Einfachste, weil der Name immer als Label verwendet wird und überall abzulesen ist.

Auch hier soll beachtet werden, dass diese Methode nur funktioniert wenn das Dokument nicht in einem Kompendium ist. Außerdem kann der Name auf ungewollte Dokumente verweisen, wenn mehrere Dokumente mit demselben Namen existieren.
