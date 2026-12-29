# PROJECT_CONTEXT – GainTrace

## 1. Produkt-Kern
- **App-Name:** GainTrace (`com.gaintrace.app`)
- **Ziel:** Digitalisierung eines papierbasierten DIN-A4-Krafttrainingssystems. Offline, werbefrei, kein Account, datenschutzfreundlich.
- **Zielgerät:** Google Pixel 11 Pro.
- **Sprachen:** Deutsch & Englisch (Standard: Systemsprache).
- **Theme:** Material 3 (System / Hell / Dunkel), blaue Akzentfarbe.

## 2. Feste Funktions- & UX-Entscheidungen
- **Diagramm:** Unverbundene Punktwolke. Y = Gewicht (kg, dynamisch), X = nach Sätzen ODER nach Datum. Wiederholungszahl direkt über dem Marker. Vertikale Trennlinie am Ende jeder Einheit. Scrollbar & zoombar, Tipp auf Punkt öffnet Bearbeiten/Löschen.
- **Diagramm-Darstellung (global einstellbar):**
  - Formen: X (Standard), Punkt, Kreis, Raute.
  - Farb-Presets (Hell/Dunkel kontrastgeprüft): GainTrace Blau, Barrierefrei (Okabe-Ito), Smaragd, Koralle, Bernstein, Monochrom.
  - Canvas-Hintergrund: Standard, AMOLED/Hoher Kontrast, DIN-A4 Papier.
  - Gitternetzlinien: Vollständig, Nur Gewicht, Aus (Einheiten-Trennlinien bleiben immer sichtbar).
- **Einheiten-Logik:** Automatische Trennung nach > 3 Std. Pause (in Einstellungen anpassbar). Kein manueller „Neue Einheit“-Button.
- **Satzeingabe:** Übernimmt letzte Werte, große +/- Tasten, klickbares Inkrement-Badge (±2,5 kg etc.), direkte Zahleneingabe, Körpergewicht (0 kg) & negative Werte pro Übung aktivierbar, Rückgängig-Snackbar.
- **Pausentimer:** Groß über dem Diagramm + Weckersymbol für kurzes akustisches/haptisches Signal bei Überschreitung.
- **Übungsübersicht:** Mini-Diagramme + sortierbar (Eigene Reihenfolge, Zuletzt trainiert, A–Z).
- **Backup:** JSON-Export & -Import.

## 3. Aktueller Stand
- **PWA-Version (GitHub Pages):** Fertig (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).
- **Native Android-Version (Kotlin / Compose / Room):** MVP-Code (Etappen 1–5) vollständig entworfen, bereit für späteren GitHub-Actions-APK-Build.
