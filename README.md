# CTBTO – IMS 3D-Globus

Interaktiver 3D-Globus (Single-File-App mit `globe.gl`) zur Veranschaulichung des **International Monitoring System (IMS)** der CTBTO – erstellt für ein Schulreferat.

## Funktionen
- **3D-Globus & Stationen:** Filtern nach den vier Messtechnologien (*Seismisch*, *Hydroakustisch*, *Infraschall*, *Radionuklid*) sowie Live-Suche nach Stationsname oder -code.
- **Szenario-Simulation:** Vergleich eines unterirdischen Tests (*Punggye-ri*) mit einem natürlichen Erdbeben (*Tōhoku*) inklusive Pause-Funktion und Geschwindigkeit (`0.5×`, `1×`, `2×`).
- **Auto-Führung:** Automatische Tour zu vier ausgewählten Beispielstationen.
- **Klassenquiz (Offline):** Gemeinsames Rätseln am Beamer, komplett ohne Server oder Live-Abstimmung.
- **Zweisprachig (DE / EN):** Direkter Sprachwechsel im Menü.
- **Zuverlässiger Fallback:** Falls `stations.json` nicht geladen werden kann, greift automatisch ein eingebauter Notfall-Datensatz.

## Nutzung & Hosting
1. `index.html` (und optional `stations.json`) in den Hauptordner des Repositories legen.
2. Für **GitHub Pages:** unter *Settings → Pages → Deploy from a branch* den Branch `main` und `/ (root)` wählen.
3. Alternativ kann die `index.html` einfach lokal im Browser geöffnet werden (Internetverbindung für die Globus-Texturen nötig).

## Tastenkürzel
| Taste | Funktion |
| :--- | :--- |
| **`H`** | UI / Fokus-Modus ein- und ausblenden |
| **`R`** | Globus auf Übersicht zurücksetzen |
| **`Z`** | Zum letzten Blickwinkel zurückspringen |
| **`Q`** | Klassenquiz öffnen / schließen |
| **`Leertaste`** | Auto-Rotation starten / pausieren |
| **`Enter`** | In der Suchleiste: ersten Treffer direkt anfliegen |

## Hinweis zur didaktischen Vereinfachung
Dieses Projekt ist für den **Schulunterricht** aufbereitet. Fachbegriffe und Messzusammenhänge wurden bewusst vereinfacht (z. B. *„Quelle dicht unter der Oberfläche“* statt geophysikalischer Fachausdrücke wie flache Hypozentren oder P-Wellen-Tiefenphasen). Die Simulationen dienen als anschauliches Modell und bilden keine realen Rohdaten-Analysen ab.
