# TASTKERN

TASTKERN macht aus deinem VoCore-Display einen Begleiter für Schreibtisch und Simracing-Rig.
Uhr, Wetter, Kalender, Musik, PC-Werte, Radio und ein Browser laufen kostenlos.
Mit **TASTKERN Plus** kommen Streckenkarte und Schaltblitz fürs Simracing (nur Windows), Bambu-Lab-Drucker, Philips Hue und mehrere Displays dazu.
**TASTKERN Productivity** bringt Stream-Deck-Tasten für Fusion, OrcaSlicer, Word, Excel und DaVinci Resolve. Dafür brauchst du kein Display, nur ein Elgato Stream Deck.
**TASTKERN Max** enthält beides.

**[TASTKERN herunterladen](../../releases/latest)** · [Lizenzen kaufen](https://formkern.com/tastkern) · [Datenschutz](https://formkern.com/datenschutz-tastkern) · [Kontakt](mailto:kontakt@formkern.com)

## Installieren

Unter **[Releases](../../releases/latest)** die passende Datei herunterladen:

- **Windows 10 oder 11:** `TASTKERN-Setup-x.y.z.w.exe` starten und den Schritten folgen. Das Setup fragt, was du installieren möchtest, auch die Stream-Deck-Plugins.
- **Mac (Apple Silicon):** `TASTKERN-x.y.z.w-mac.dmg` öffnen und TASTKERN in den Ordner „Programme“ ziehen. Beim ersten Start fragt ein Fenster, was du einschalten möchtest.

Dann das Display anschließen. TASTKERN erkennt es von selbst. Ein Elgato Stream Deck ist optional.

**Warnung beim ersten Start:** TASTKERN kommt von einem kleinen Entwickler ohne teures Zertifikat von Microsoft oder Apple.

- Windows zeigt vielleicht „Der Computer wurde durch Windows geschützt“. Klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.
- Der Mac meldet vielleicht, dass TASTKERN nicht geöffnet werden kann. Öffne dann Systemeinstellungen → Datenschutz & Sicherheit und klick unten bei TASTKERN auf „Dennoch öffnen“.

## Stream-Deck-Profile

Fertige Profile zum Importieren gibt es [hier](https://github.com/FORMKERN/TASTKERN/releases/tag/profile). Datei herunterladen und doppelt anklicken.

## Updates

TASTKERN sucht auf Wunsch selbst nach neuen Versionen und meldet sich, wenn eine neue da ist.
Unter Windows installiert TASTKERN das Update nach deiner Bestätigung selbst. Jedes Windows-Setup ist von FORMKERN digital signiert (Datei `.sig` neben dem Setup), und TASTKERN installiert es nur, wenn die Signatur stimmt.
Am Mac zeigt TASTKERN die neue Version an und verlinkt die DMG. Die Dateien `.sha256` enthalten die Prüfsumme zum Vergleichen.

## Dieses Repository

Hier liegen nur die fertigen Setups und die Versionshinweise. Der Quelltext von TASTKERN ist nicht öffentlich.
TASTKERN enthält Open-Source-Bestandteile (unter anderem Qt for Python, LGPL 3, und FFmpeg, LGPL 2.1).
Ihre Lizenztexte liegen nach der Installation im Ordner `lizenzen`, den Quelltext von FFmpeg liefert das Setup mit.

Fehler gefunden oder eine Idee? Schreib an kontakt@formkern.com oder öffne ein Issue.

---

**English:** TASTKERN turns a VoCore display into a companion for your desk and sim rig. Download the setup for
Windows 10/11 or the DMG for Mac from [Releases](../../releases/latest).
TASTKERN Plus requires a VoCore MPRO display and adds track maps and shift lights (Windows only), printer and Hue control.
TASTKERN Productivity only needs an Elgato Stream Deck and adds keys for Fusion, OrcaSlicer, Office and DaVinci Resolve.
TASTKERN Max includes both: [formkern.com/tastkern](https://formkern.com/tastkern).

© FORMKERN, Hendrik Schwalm. Alle Rechte vorbehalten, soweit nicht anders angegeben.
