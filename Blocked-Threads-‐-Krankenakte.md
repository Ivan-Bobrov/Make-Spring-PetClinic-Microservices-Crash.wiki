# Blocked Threads - Krankenakte

Beim Antipattern Blocked Threads geht es darum, dass bestimmte Aktionen blockierte Threads auslösen, wodurch bestimmte Ressourcen nicht mehr für alle User abrufbar sind.

## Anleitung für Dozenten

Das Antipattern wurde anhand einer Krankenakte für die einzelnen Haustiere implementiert.
- Beim Abrufen der Krankenakte wird ein Lock auf 