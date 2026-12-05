# voltbridge-node-updates

Signierte Update-Pakete für VOLTBRIDGE-Geräte (nur Manifeste und Pakete, kein Quelltext). Ausgeliefert über **https://updates.voltbridge.de** (GitHub Pages).

- Je Variante ein Ordner: `node-s/` (NODE S), `node-m/` (NODE M), später `node-home/`.
- Darin `manifest.json`, `manifest.json.minisig` und die im Manifest genannte `.deb`.
- Signiert offline mit dem Update-Schlüssel **D5F02B3E9C7AC491** (minisign). Das Gerät prüft Signatur und SHA-256 vor jeder Installation, sichert vorher und stellt bei Fehlern den alten Stand wieder her.
- Abruf am Gerät nur über „Jetzt nach Updates suchen“ auf der Geräteseite (automatischer Abruf aus, `UPDATE_AUTO=off`).
- **Nur für Testgeräte** (Klick-Dummy-Stände), nicht für Kundenanlagen.

## Changelog

### NODE S 1.411+v5 – 05.12.2026 (`dummy-design-s-1-411-v5`)
- Enthält v2 bis v4.
- WLAN in der Einrichtung, Update-Upload, Sicherung und System in der neuen Oberfläche.
- Einrichtung wird am Gerät abgeschlossen, IBN-Protokoll lädt echt, Klemmentest, Netzbetreiber, Fernzugriff, Passwortänderung, NTP, LAN/IP und Neustart sind an das Gerät angebunden (Befund #250).
- Bezug: #247, #250 (voltbridge-node-os).

### NODE S 1.411+v4 – 05.12.2026 (`dummy-design-s-1-411-v4`, nicht veröffentlicht)
- Vollständige Ersteinrichtung im Dummy-Design.

### NODE S 1.411+v3 – 05.12.2026 (`dummy-design-s-1-411-v3`)
- Enthält alle Änderungen aus 1.411+v2.
- Echte Netzwerkprüfung statt Beispielwerten.
- Übersicht zeigt die Werte aus dem Gerät.
- Knopf „evcc aktualisieren“ auf der neuen Oberfläche.
- Bezug: #246, #247 (voltbridge-node-os).

### NODE S 1.411+v2 – 05.12.2026 (`dummy-design-s-1-411-v2`, nicht veröffentlicht)
- Geräteseite im Design des Klick-Dummys direkt unter `/` (ersetzt die Vorschau unter `/vorschau`).

### NODE M 1.412+v1 – 05.12.2026 (`vorschau-dummy-m-1-412-v1`)
- Klick-Dummy der Geräteseite als zusätzliche Seite `/vorschau` (nur Beispielwerte, steuert nichts). Echte Geräteseite unverändert.

### NODE S 1.411+v1 – 05.12.2026 (`vorschau-dummy-s-1-411-v1`, ersetzt durch 1.411+v3)
- Klick-Dummy der Geräteseite als zusätzliche Seite `/vorschau` (nur Beispielwerte, steuert nichts). Echte Geräteseite unverändert.
