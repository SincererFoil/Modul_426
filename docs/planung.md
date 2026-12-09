# Planung, Story Points und Arbeitsaufteilung

**Status:** Arbeitsgrundlage für das nächste Team Planning. Termine und Zuständigkeiten sind erst nach gemeinsamer Bestätigung verbindlich. Product Owner priorisiert die Stories; das Team schätzt und entscheidet, wie viel es bei seiner tatsächlichen Verfügbarkeit schafft.

## Story Points

Story Points beschreiben den **relativen Aufwand samt Schwierigkeit und Unsicherheit**, keine Stunden. Das Team schätzt gemeinsam mit 1, 2, 3, 5, 8. Ab 13 Punkten wird eine Story vor dem Sprint aufgeteilt.

| Punkte | Orientierung am Rezeptprojekt |
| --- | --- |
| 1 | Kleine Änderung mit bekanntem Muster, etwa ein vorhandenes Feld anzeigen |
| 2 | Kleine Funktion mit wenigen Änderungen und gut verstandenen Abhängigkeiten |
| 3 | Überschaubare Story mit Formular oder API und Tests, etwa Registrierung, **wenn** das Grundgerüst steht |
| 5 | Mehrere Teile oder neue Regeln über Frontend, Backend und Datenbank hinweg, etwa privates Rezept erfassen |
| 8 | Grosse oder unklare Story; vor Einplanung möglichst zerlegen |

Das sind Vergleichswerte, keine festen Zeitversprechen. Bestehende Schätzungen sind Vorschläge und werden gemeinsam überprüft. **Zeit** wird separat geplant: verfügbare Stunden pro Person bis zum Sprintende, inklusive Review, Tests und Dokumentation. Die Summe der Punkte ist erst nach einem abgeschlossenen Sprint ein Anhaltspunkt für die nächste Auswahl.

## Sprintplanung

Der Projektantrag nennt als Ziel für Sprint 1 Registrierung, Anmeldung, Abmeldung, private Rezepte und eigene Rezepte; für Sprint 2 öffentliche Rezepte. In PR #20 sind **8.–31. Dezember 2026** und **1.–19. Januar 2027** als Sprinttermine vorgeschlagen. Das Team bestätigt Termine und Verfügbarkeit, insbesondere über Ferien und Feiertage.

| Sprint | Bereits zugeordnete Issues | Aktuelle Summe | Entscheidung im Planning |
| --- | --- | ---: | --- |
| 1 | #11, #13, #14, #1, #15 | 18 Punkte | Abhängigkeiten, Kapazität und Sprintziel prüfen |
| 2 | #12, #4, #2 sowie #3, #5–#10 | 38 Punkte | Nur eine machbare Auswahl fest zusagen; Rest ins Backlog |

**Wichtig:** Die 38 Punkte für Sprint 2 enthalten auch Funktionen, die der Projektantrag als nachrangig bezeichnet. Die aktuelle Milestone-Zuordnung ist noch keine realistische Zusage. Der Product Owner priorisiert, und das Team entfernt nach gemeinsamer Entscheidung nicht ausgewählte Stories aus dem Sprint-Milestone.

## Kapazität vor der Auswahl eintragen

| Person | Rolle | Verfügbare Stunden bis Sprintende | Übernommene Aufgabe / Issue | Geplanter PR-Termin |
| --- | --- | ---: | --- | --- |
| Tiger | Product Owner | offen | offen | offen |
| Diego | Scrum Master | offen | offen | offen |
| Lorik | Developer | offen | offen | offen |
| Ahmad | Developer | offen | offen | offen |
| Emanuel | Developer | offen | offen | offen |

Jede Person bestätigt ihre eigene Verfügbarkeit und übernimmt mindestens eine klar prüfbare Aufgabe. Rollen schliessen Entwicklungsarbeit nicht aus. Die Einträge werden im Sprint Planning mit realen Angaben ersetzt; leere Felder sind keine Zusagen.

## Abhängigkeiten und erste Arbeitspakete

1. Gemeinsames Grundgerüst und Startanleitung als eigenes Issue: Spring Boot, Angular und Datenbank starten lokal. Ein PR zeigt den Start und dokumentiert die Befehle.
2. API-Vertrag für Nutzer und Rezepte als eigenes Issue: Endpunkte, Request/Response und Fehlerfälle zusammen festlegen. Erst danach Frontend und Backend unabhängig umsetzen.
3. #11 Registrierung und #13 Anmeldung: Backend und Frontend als getrennte Tasks/PRs planen, sofern die Schnittstelle steht; Passwort- und Zugriffstests einschliessen.
4. #1 privates Rezept und #15 eigene Rezepte: Eigentümerprüfung im Backend testen; kein Vertrauen auf eine vom Client gesendete Eigentümer-ID.
5. #14 Abmeldung sowie anschliessend #12, #4 und #2 nach verfügbarer Zeit.

Zum Start jedes gemeinsamen Arbeitstermins: Was ist seit dem letzten Termin fertig, was folgt als Nächstes, was blockiert? Blocker gehören ins Issue. Ein Issue wird **erst** nach der [Definition of Done](definition-of-done.md) geschlossen. Am Sprintende: lauffähige Ergebnisse zeigen, Feedback als Issue/Kommentar festhalten und eine konkrete Verbesserung für den nächsten Sprint vereinbaren.
