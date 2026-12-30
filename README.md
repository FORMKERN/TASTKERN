# TASTKERN

TASTKERN zeigt dir auf einem kleinen Display, was du sonst auf dem Monitor suchst: am Schreibtisch Uhr, Wetter, Kalender und Musik, am Rig Streckenkarte, Gang und Flaggen.
Als Display dient ein VoCore, ein normaler Monitor oder dein Handy bzw. Tablet im Browser, ohne App.

**[TASTKERN herunterladen](../../releases/latest)** · [Lizenzen kaufen](https://formkern.com/tastkern) · [Datenschutz](https://formkern.com/datenschutz-tastkern) · [Kontakt](mailto:kontakt@formkern.com)

## Was ist drin?

| | |
|---|---|
| **Ohne Lizenz** | Ein Display mit Uhr, Wetter, Kalender, Musik, PC-Werten, Radio, Timer und Browser. Beim Fahren Gang und km/h. |
| **TASTKERN Plus** | Das ganze Cockpit fürs Simracing (nur Windows), Philips Hue, Bambu-Lab-Drucker, mehrere Displays gleichzeitig. |
| **TASTKERN Productivity** | Stream-Deck-Tasten für Fusion, SolidCraft, OrcaSlicer, Word, Excel und DaVinci Resolve. Photoshop, Lightroom, Premiere Pro, Final Cut Pro und Logic Pro als Beta. Du brauchst dafür nur ein Elgato Stream Deck, kein Display. |
| **TASTKERN Max** | Plus und Productivity zusammen. |

Die Tasten für Bambu Studio funktionieren auch ohne Lizenz. Ein Schlüssel gilt für einen Rechner und lässt sich beim Wechsel wieder freigeben.

## Simracing (nur Windows)

Das Cockpit zeigt unter anderem Streckenkarte, Schaltblitz, Radar, Flaggen, Abstände, Sprit und Rundenzeiten. Die Kacheln ordnest du selbst an. Rennflaggen können auch deine Philips-Hue-Lampen färben.

- **Gefahren und getestet:** iRacing, Assetto Corsa Competizione, Assetto Corsa EVO, Assetto Corsa Rally
- **Eingebaut, aber noch nicht im Spiel getestet:** Assetto Corsa, Le Mans Ultimate, Automobilista 2

Nicht jedes Spiel liefert alle Werte. In iRacing gibt es zum Beispiel Reifenwerte erst nach dem Boxenstopp.

## Welches Display?

- **VoCore (MPRO, USB):** getestet mit dem 5-Zoll-Modell. TASTKERN erkennt es von selbst, sobald es angesteckt ist.
- **Monitor:** als Fenster oder im Vollbild.
- **Handy oder Tablet:** in den Einstellungen unter „Allgemein“ einschalten, QR-Code scannen, fertig. Beide Geräte müssen im selben WLAN sein. Das Handy kann auch als Tastenfeld dienen, falls du kein Stream Deck hast.

Ein Elgato Stream Deck ist für TASTKERN optional, nur Productivity braucht eins.

## Installieren

Unter **[Releases](../../releases/latest)** die passende Datei herunterladen:

- **Windows 10 oder 11:** `TASTKERN-Setup-x.y.z.w.exe` starten und den Schritten folgen. Das Setup fragt, was du installieren möchtest, auch die Stream-Deck-Plugins.
- **Mac (Apple Silicon):** `TASTKERN-x.y.z.w-mac.dmg` öffnen und TASTKERN in den Ordner „Programme“ ziehen. Beim ersten Start fragt ein Fenster, was du einschalten möchtest.

**Warnung beim ersten Start:** TASTKERN kommt von einem kleinen Entwickler ohne teures Zertifikat von Microsoft oder Apple.

- Windows zeigt vielleicht „Der Computer wurde durch Windows geschützt“. Klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.
- Ist unter Windows 11 „Smart App Control“ eingeschaltet, blockiert Windows das Setup ganz. Dann lässt sich TASTKERN auf diesem Rechner nicht installieren, solange es an ist.
- Der Mac meldet vielleicht, dass TASTKERN nicht geöffnet werden kann. Öffne dann Systemeinstellungen → Datenschutz & Sicherheit und klick unten bei TASTKERN auf „Dennoch öffnen“.

## Stream-Deck-Profile

Fertige Profile zum Importieren gibt es [hier](https://github.com/FORMKERN/TASTKERN/releases/tag/profile). Datei herunterladen und doppelt anklicken.

## Updates

TASTKERN sucht selbst nach neuen Versionen. Das kannst du in den Einstellungen abschalten.
Unter Windows installiert TASTKERN das Update, nachdem du es bestätigt hast, und nur, wenn die Signatur von FORMKERN stimmt (Datei `.sig` neben dem Setup). Am Mac zeigt TASTKERN die neue Version an und verlinkt die DMG. Die Dateien `.sha256` enthalten die Prüfsumme zum Vergleichen.

## Dieses Repository

Hier liegen nur die fertigen Setups und die Versionshinweise. Der Quelltext von TASTKERN ist nicht öffentlich.
TASTKERN enthält Open-Source-Bestandteile (unter anderem Qt for Python, LGPL 3, und FFmpeg, LGPL 2.1). Ihre Lizenztexte liegen nach der Installation im Ordner `lizenzen`, den Quelltext von FFmpeg liefert das Setup mit.

Das Release „Eifel-Paket“ musst du nicht von Hand laden. TASTKERN holt es selbst, wenn du es einschaltest.

Fehler gefunden oder eine Idee? Schreib an kontakt@formkern.com oder öffne ein Issue.

---

**English:** TASTKERN shows clock, weather, calendar, music and PC stats on a small display next to your monitor, and a race cockpit on your sim rig. It runs on a VoCore MPRO display, a regular monitor or your phone's browser, no app needed. Download the setup for Windows 10/11 or the DMG for Mac (Apple Silicon) from [Releases](../../releases/latest).

- **Without a license:** one display with the desk features, plus gear and speed while driving.
- **TASTKERN Plus:** full cockpit with track map, shift light, radar and flags (Windows only), Philips Hue, Bambu Lab printers, multiple displays. Tested with iRacing, ACC, AC EVO and AC Rally.
- **TASTKERN Productivity:** Stream Deck keys for Fusion, SolidCraft, OrcaSlicer, Office, DaVinci Resolve and more. Only needs an Elgato Stream Deck.
- **TASTKERN Max:** both. [formkern.com/tastkern](https://formkern.com/tastkern)

© FORMKERN, Hendrik Schwalm. Alle Rechte vorbehalten, soweit nicht anders angegeben.
