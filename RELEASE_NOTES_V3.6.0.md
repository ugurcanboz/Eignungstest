# Eignungstest-Trainer V3.6.0

## Foundation & Mobile Evolution

Dieses Update stabilisiert die App als echtes Plattform-Grundgerüst. Fokus liegt bewusst auf Profilverwaltung, mobiler Bedienbarkeit und Dashboard-Struktur statt auf riskanten Großfeatures.

## Neu

- Profilverwaltung mit festem `player_id`-System
- Name kann nachträglich geändert werden
- lokale Ergebnisse behalten die stabile interne Zuordnung
- Dashboard für Smartphones kompakter aufgebaut
- feste Bottom Navigation auf kleinen Displays
- Profilbereich mit Spieler-ID und Versionsstand
- V3.6 Storage Keys mit nicht-destruktiver Legacy-Migration
- PWA Cache auf V3.6 aktualisiert

## Stabilitätsprinzip

Bestehende V3.5.5 Ergebnisse und Profile werden nicht gelöscht. Die App migriert lokal weiter und legt neue V3.6 Keys an.

## Hinweis

Die Cloud-Highscore-Tabelle bleibt kompatibel mit der bisherigen Supabase-Struktur. Das Update fügt bewusst keine neuen Pflichtspalten hinzu, damit der bestehende Cloud-Sync nicht bricht.
