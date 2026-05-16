# Eignungstest-Trainer V3.5.5

## Stable Cleanup & Cache Alignment

Dieses Update bereinigt die V3.5.4-Basis ohne neue Lernfeatures einzubauen. Ziel war Stabilität, saubere Versionierung und weniger Altlasten vor dem nächsten Funktionsausbau.

### Bereinigt
- HTML-Titel, UI-Badges und PWA-Anzeige auf V3.5.5 vereinheitlicht
- Service-Worker-Cache von alten V3.5.3-Resten auf V3.5.5 gehoben
- App-interne Version, Runtime-Sync-Modus und PWA-Konfiguration angeglichen
- Backup-Dateiname aktualisiert
- Storage-Keys auf V3.5.5 gesetzt, alte V3.5.3-Daten bleiben als Legacy-Migration erhalten
- Question-Bank-Kommentar und Cloud-Setup-Dokumentation aktualisiert

### Stabilisiert
- Keine neuen Generatoren eingebaut
- Keine aktiven Lernfeatures verändert
- Cloud-Highscore bleibt aktiv, fällt aber bei Verbindungsproblemen sauber auf lokale Anzeige zurück
- Offline/PWA-Cache ist klar trennbar und zurücksetzbar

### Prüfung
- JavaScript-Syntax geprüft
- Service-Worker-Syntax geprüft
- ZIP-Struktur geprüft
