# Eignungstest-Trainer PWA V3.6.2 – Stability UX QC

## Fokus
Qualitätscheck, Bugfixing und mobile Stabilisierung nach V3.6.1.

## Behoben
- Profilbereich auf Smartphones wieder sichtbar gemacht.
- Namensspeicherung robuster gemacht: Profil-Eingabe und Setup-Eingabe werden sauber getrennt.
- Speichern per Button und Enter verarbeitet denselben stabilen Pfad.
- Bottom Navigation wird beim Rendern aus dem App-Container gelöst und direkt an den Body gehängt, damit `position: fixed` auf iOS nicht durch Container-/Backdrop-Effekte ausgehebelt wird.
- Mobile Dashboard stärker verdichtet: kein doppelter Quick-Action-Bereich auf kleinen Displays, Zusatzwidgets in ausklappbarem Bereich.
- Kleine Displays unter 370px zusätzlich abgesichert.
- Cache-Version auf V3.6.2 gehoben.
- Backup-Dateiname auf V3.6.2 aktualisiert.

## Qualitätscheck
- JavaScript Syntaxcheck bestanden.
- Service Worker Syntaxcheck bestanden.
- App-Handler gegen `App.*`-Aufrufe geprüft.
- Doppelte HTML-IDs geprüft.
- PWA-Cache-Version geprüft.

## Hinweis
Nach Installation im Browser/PWA bitte einmal Cache zurücksetzen oder die App neu installieren, damit alte Service-Worker-Dateien nicht weiter ausgeliefert werden.
