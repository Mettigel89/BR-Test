# BR-PWA (v31, mit QR) – GitHub Pages, offline
Funktionen:
- QR scannen & generieren (JSON mit frn, typ, liegend, sitzend – Standard 0/0)
- Typ-Erkennung: zuerst externe Funktion (z. B. `detectVehicleTypeBR`), sonst Fallback (abschaltbar via `window.BR_PWA_DISABLE_HEURISTIC=true`)
- Fahrzeugmeldekarte (PDF, A4) & QR-Sticker (PDF, A6)
- QR-Buttons in vorhandene „Lagemeldung“-Leiste; wenn nicht auffindbar → Fallback-Sticky-Bar oben; kein Überlagern von Zoom
- PWA offline, WakeLock, Schließen-Bestätigung, Audio-Unlock, Darkmode-Prompt

Deploy (GitHub Pages):
1. Repo erstellen → entpackte Inhalte hochladen.
2. Commit auf `main` → Actions laden Libs nach `/lib` und deployen.
3. Seiten-URL öffnen mit `/index.html?v=31`, PWA installieren.

Hinweis: Beim ersten Laden warten bis der Pages-Deploy durch ist, damit `/lib` existiert. Danach funktioniert alles offline.
