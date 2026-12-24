# voltbridge-node-updates

Signierte Update-Pakete für VOLTBRIDGE-Geräte (nur Manifeste und Pakete, kein Quelltext). Ausgeliefert über **https://updates.voltbridge.de** (GitHub Pages).

- Je Variante ein Ordner: `node-s/` (NODE S), `node-m/` (NODE M), später `node-home/`.
- Darin `manifest.json`, `manifest.json.minisig` und die im Manifest genannten `.deb` (NODE S: VOLTBRIDGE-Paket und evcc, NODE M: VOLTBRIDGE-Paket und Modulpaket).
- Signiert mit dem Update-Schlüssel **D5F02B3E9C7AC491** (minisign). Das Gerät prüft Signatur und SHA-256 jedes Pakets vor der Installation, sichert vorher und stellt bei Fehlern den alten Stand wieder her. Antwortet die Geräteseite nach dem Update nicht, gilt das Update als fehlgeschlagen und die vorherige Version kommt zurück (ab 0.9.2).
- Abruf am Gerät nur über „Jetzt nach Updates suchen“ auf der Geräteseite (automatischer Abruf aus, `UPDATE_AUTO=off`).
- Stand: Version **0.9.2** (NODE S r510 mit evcc 0.321.1, Release `voltbridge-node-s-proto-20261224-r510`; NODE M r512 mit Modulpaket, Release `voltbridge-node-m-proto-20261224-r512`), Update für Geräte mit 0.9.0 (21.12.2026: NODE S r494, NODE M r498). 0.9.1 wurde nicht veröffentlicht, ihre Änderungen stecken in 0.9.2. Ältere `.deb` bleiben liegen.

## Veröffentlichen

- **Regelweg: Signierung im Runner.** Der Workflow `update-signieren` im Repo `voltbridge-node-os` holt die Pakete aus einem grünen Lauf bzw. Release, erzeugt das Manifest, signiert es mit dem Update-Schlüssel (nur als GitHub-Secret der Umgebung `update-veroeffentlichen`), prüft die Signatur und legt Manifest, Signatur, Pakete und den Eintrag in `changelog.json` hier ab (Push auf `main` ohne Force). Vor dem ersten echten Lauf einmal der Prüfmodus (`nur_pruefen`, prüft nur Secrets und Deploy-Key), danach immer ein Trockenlauf ohne Push. Den echten Lauf startet nur hummel-energize. Anleitung: `docs/hardware/update-veroeffentlichen.md` in `voltbridge-node-os`.
- **Rückfall: Laptop-Weg** (`C:\vb-update\`), wenn der Runner ausfällt oder Secrets fehlen: Manifest erzeugen, mit `signieren.ps1` signieren, prüfen, mit `hochladen.ps1` ablegen, `changelog.json` von Hand ergänzen. Beide Wege erzeugen dieselbe Ablage; ein Gerät unterscheidet sie nicht.
- Je Variante ein Lauf, erst NODE S, dann NODE M. Laufen beide am selben Tag mit demselben Titel, ergänzt NODE M den Eintrag von NODE S in `changelog.json` (ein gemeinsamer Eintrag). Hier liegen nie Schlüssel, Kennwörter oder Tokens.

## Changelog (öffentlich)

Die Startseite https://updates.voltbridge.de/ (`index.html`) zeigt den öffentlichen Changelog im VOLTBRIDGE-CD.

- **Einzige Quelle:** `changelog.json` (Versionen in Kundensprache, freigegebene/in Prüfung/zurückgezogene evcc-Versionen). Neue Version: Eintrag oben in `versionen` einfügen, `stand` anpassen.
- Die Kacheln „aktuelle Version“ lesen `node-s/manifest.json` und `node-m/manifest.json` direkt – dort nichts doppelt pflegen.
- Sprungmarken für die Geräteseite: `https://updates.voltbridge.de/#node-s` und `#node-m` (filtern auf die Variante), `#evcc`.
- Keine Details zu Sicherheitslücken vor dem Fix, keine internen Issue-Nummern (öffentliche Seite).
- Schrift Archivo (SIL OFL 1.1, `assets/fonts/`), Logo aus `voltbridge-node-os/assets/branding/`. Keine externen Abrufe.
- Pfade `node-s/`, `node-m/` und deren Dateien nicht umbenennen: die Geräte rufen sie ab.
