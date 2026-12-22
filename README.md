# voltbridge-node-updates

Signierte Update-Pakete für VOLTBRIDGE-Geräte (nur Manifeste und Pakete, kein Quelltext). Ausgeliefert über **https://updates.voltbridge.de** (GitHub Pages).

- Je Variante ein Ordner: `node-s/` (NODE S), `node-m/` (NODE M), später `node-home/`.
- Darin `manifest.json`, `manifest.json.minisig` und die im Manifest genannten `.deb` (NODE S: VOLTBRIDGE-Paket und evcc, NODE M: VOLTBRIDGE-Paket und Modulpaket).
- Signiert mit dem Update-Schlüssel **D5F02B3E9C7AC491** (minisign). Das Gerät prüft Signatur und SHA-256 jedes Pakets vor der Installation, sichert vorher und stellt bei Fehlern den alten Stand wieder her. Antwortet die Geräteseite nach dem Update nicht, gilt das Update als fehlgeschlagen und die vorherige Version kommt zurück (ab 0.9.1).
- Abruf am Gerät nur über „Jetzt nach Updates suchen“ auf der Geräteseite (automatischer Abruf aus, `UPDATE_AUTO=off`).
- Stand: Pilotversion **0.9.1**, erstes Update im Pilot für Geräte mit 0.9.0 (21.12.2026: NODE S r494 mit evcc 0.321.1, NODE M r498 mit Modulpaket). Ältere `.deb` bleiben liegen.

## Veröffentlichen

- **Regelweg: Signierung im Runner.** Der Workflow `update-signieren` im Repo `voltbridge-node-os` holt die Pakete aus einem grünen Lauf bzw. Release, erzeugt das Manifest, signiert es mit dem Update-Schlüssel (nur als GitHub-Secret der Umgebung `update-veroeffentlichen`), prüft die Signatur und legt Manifest, Signatur, Pakete und den Eintrag in `changelog.json` hier ab (Push auf `main` ohne Force). Zuerst immer ein Trockenlauf ohne Push. Den echten Lauf startet nur hummel-energize. Anleitung: `docs/hardware/update-veroeffentlichen.md` in `voltbridge-node-os`.
- **Rückfall: Laptop-Weg** (`C:\vb-update\`), wenn der Runner ausfällt oder Secrets fehlen: Manifest erzeugen, mit `signieren.ps1` signieren, prüfen, mit `hochladen.ps1` ablegen, `changelog.json` von Hand ergänzen. Beide Wege erzeugen dieselbe Ablage; ein Gerät unterscheidet sie nicht.
- Je Variante ein Lauf, erst NODE S, dann NODE M. Hier liegen nie Schlüssel, Kennwörter oder Tokens.

## Changelog (öffentlich)

Die Startseite https://updates.voltbridge.de/ (`index.html`) zeigt den öffentlichen Changelog im VOLTBRIDGE-CD.

- **Einzige Quelle:** `changelog.json` (Versionen in Kundensprache, freigegebene/in Prüfung/zurückgezogene evcc-Versionen). Neue Version: Eintrag oben in `versionen` einfügen, `stand` anpassen.
- Die Kacheln „aktuelle Version“ lesen `node-s/manifest.json` und `node-m/manifest.json` direkt – dort nichts doppelt pflegen.
- Sprungmarken für die Geräteseite: `https://updates.voltbridge.de/#node-s` und `#node-m` (filtern auf die Variante), `#evcc`.
- Keine Details zu Sicherheitslücken vor dem Fix, keine internen Issue-Nummern (öffentliche Seite).
- Schrift Archivo (SIL OFL 1.1, `assets/fonts/`), Logo aus `voltbridge-node-os/assets/branding/`. Keine externen Abrufe.
- Pfade `node-s/`, `node-m/` und deren Dateien nicht umbenennen: die Geräte rufen sie ab.
