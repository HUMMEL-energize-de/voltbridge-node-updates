# voltbridge-node-updates

Signierte Update-Pakete für VOLTBRIDGE-Geräte (nur Manifeste und Pakete, kein Quelltext). Ausgeliefert über **https://updates.voltbridge.de** (GitHub Pages).

- Je Variante ein Ordner: `node-s/` (NODE S), `node-m/` (NODE M), später `node-home/`.
- Darin `manifest.json`, `manifest.json.minisig` und die im Manifest genannte `.deb`.
- Signiert offline mit dem Update-Schlüssel **D5F02B3E9C7AC491** (minisign). Das Gerät prüft Signatur und SHA-256 vor jeder Installation, sichert vorher und stellt bei Fehlern den alten Stand wieder her.
- Abruf am Gerät nur über „Jetzt nach Updates suchen“ auf der Geräteseite (automatischer Abruf aus, `UPDATE_AUTO=off`).
- Seit 21.12.2026 Pilotversion 0.9.0 (NODE S r494 mit evcc 0.321.1, NODE M r498 mit Modulpaket). Ältere `.deb` bleiben liegen.

## Changelog (öffentlich)

Die Startseite https://updates.voltbridge.de/ (`index.html`) zeigt den öffentlichen Changelog im VOLTBRIDGE-CD.

- **Einzige Quelle:** `changelog.json` (Versionen in Kundensprache, freigegebene/in Prüfung/zurückgezogene evcc-Versionen). Neue Version: Eintrag oben in `versionen` einfügen, `stand` anpassen.
- Die Kacheln „aktuelle Version“ lesen `node-s/manifest.json` und `node-m/manifest.json` direkt – dort nichts doppelt pflegen.
- Sprungmarken für die Geräteseite: `https://updates.voltbridge.de/#node-s` und `#node-m` (filtern auf die Variante), `#evcc`.
- Keine Details zu Sicherheitslücken vor dem Fix, keine internen Issue-Nummern (öffentliche Seite).
- Schrift Archivo (SIL OFL 1.1, `assets/fonts/`), Logo aus `voltbridge-node-os/assets/branding/`. Keine externen Abrufe.
- Pfade `node-s/`, `node-m/` und deren Dateien nicht umbenennen: die Geräte rufen sie ab.
