# Product Backlog – Digitale Rezeptliste

Stand: 15.12.2026. Die [GitHub Issues](https://github.com/SincererFoil/Modul_426/issues) sind die massgeblichen User Stories samt Akzeptanzkriterien. Diese Tabelle ordnet sie für die Planung; sie ersetzt die Issues nicht. Reihenfolge und Stunden sind Planwerte, bis der Product Owner und das Team sie im Planning bestätigen.

**Story Points** vergleichen Schwierigkeit, Umfang und Unsicherheit. Sie sind keine Umrechnung in Stunden. Die Stunden umfassen Umsetzung, Prüfung der Akzeptanzkriterien, Tests, Integration und PR-Review. Das Team passt sie nach den ersten umgesetzten Stories anhand der tatsächlichen Dauer an. Vorbereitende Arbeiten wie Projektstart, Schnittstellenabstimmung und Sprint-Events kommen hinzu.

| Rang | Issue | Story | SP im Issue | Planstunden (Team) | Bereich | Voraussetzung |
| ---: | --- | --- | ---: | ---: | --- | --- |
| 1 | [#11](https://github.com/SincererFoil/Modul_426/issues/11) | Registrierung | 3 | 3 | Sprint 1 | Grundgerüst |
| 2 | [#13](https://github.com/SincererFoil/Modul_426/issues/13) | Anmeldung und geschützte Sitzung | 5 | 7 | Sprint 1 | #11 |
| 3 | [#14](https://github.com/SincererFoil/Modul_426/issues/14) | Abmeldung | 2 | 2 | Sprint 1 | #13 |
| 4 | [#1](https://github.com/SincererFoil/Modul_426/issues/1) | Privates Rezept erfassen | 5 | 6 | Sprint 1 | #13 |
| 5 | [#15](https://github.com/SincererFoil/Modul_426/issues/15) | Eigene Rezepte anzeigen | 3 | 3 | Sprint 1 | #1 |
| 6 | [#12](https://github.com/SincererFoil/Modul_426/issues/12) | Sichtbarkeit ändern | 5 | 6 | Sprint 2 | #1, #15 |
| 7 | [#4](https://github.com/SincererFoil/Modul_426/issues/4) | Öffentliche Übersicht | 3 | 3 | Sprint 2 | #12 |
| 8 | [#2](https://github.com/SincererFoil/Modul_426/issues/2) | Öffentliche Detailansicht | 3 | 3 | Sprint 2 | #12 |
| 9 | [#9](https://github.com/SincererFoil/Modul_426/issues/9) | Eigenes Rezept bearbeiten | 3 | 3 | Product Backlog | #15 |
| 10 | [#6](https://github.com/SincererFoil/Modul_426/issues/6) | Nach Titel suchen | 3 | 2 | Product Backlog | #4 |
| 11 | [#3](https://github.com/SincererFoil/Modul_426/issues/3) | Eigenes Rezept löschen | 3 | 3 | Product Backlog | #15 |
| 12 | [#5](https://github.com/SincererFoil/Modul_426/issues/5) | Kategorie filtern | 3 | 3 | Product Backlog | #4 |
| 13 | [#10](https://github.com/SincererFoil/Modul_426/issues/10) | Favoriten | 5 | 6 | Product Backlog | #13, #2 |
| 14 | [#8](https://github.com/SincererFoil/Modul_426/issues/8) | Portionen umrechnen | 5 | 4 | Product Backlog | #2 |
| 15 | [#7](https://github.com/SincererFoil/Modul_426/issues/7) | Foto hinzufügen | 5 | 7 | Product Backlog | #9, #12 |

Die fünf Sprint-1-Kandidaten umfassen **18 SP und 21 Teamstunden für Stories**. Dazu sind **11 Stunden** für Grundgerüst/Startanleitung (4), Schnittstellenabstimmung (2), Integration/Test/Reviewvorbereitung (5) angesetzt: **32 Teamstunden** ohne Meetings und individuelle Lerndokumentation. Sprint 2 enthält im Projektantrag zunächst #12, #4 und #2: **11 SP, 12 Teamstunden für Stories**, zuzüglich Setup/Integration/Meetings je nach Stand nach Sprint 1.

**Offener Abgleich:** Im GitHub-Milestone Sprint 02 sind auch #3, #5, #6, #7, #8, #9 und #10 enthalten, obwohl ihre Issue-Texte sie als Backlog bezeichnen. Der Product Owner klärt das mit dem Team und verschiebt sie nach dem Entscheid aus dem Milestone. Die Akzeptanzkriterien bleiben in den jeweiligen Issues; Abnahme und Test werden dort beziehungsweise im PR dokumentiert.
