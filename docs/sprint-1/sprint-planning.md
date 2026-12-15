# Sprint 1 – Planungsvorschlag

**Zeitraum gemäss gemergter Teamvereinbarung:** 08.12.–31.12.2026. Der GitHub-Milestone `Sprint 01` ist derzeit auf den 19.12.2026 datiert; das Team muss den widersprüchlichen Termin vor der verbindlichen Planung angleichen. **Stand:** 15.12.2026. Dieses Dokument ist die vorbereitete Planung, kein Protokoll einer bereits durchgeführten Sitzung. Der Product Owner priorisiert, das Team wählt anhand seiner tatsächlichen Verfügbarkeit aus und der Scrum Master hält den Entscheid im Board fest.

## Sprintziel

Ein Mitglied kann sich registrieren und anmelden, ein Rezept privat speichern und unter «Meine Rezepte» wiederfinden. Ein Gast oder anderes Konto erhält keinen Zugriff auf private Details. Die Abmeldung rundet den geplanten Kontoablauf ab. Im Review wird nur die tatsächlich fertige Teilmenge vorgeführt.

## Vorgeschlagene Zuständigkeit und Aufwand

Die Stunden verteilen **geplante Arbeit**, keine behauptete Verfügbarkeit oder bereits erteilte Zusage. Meetings und persönliche Lerndokumentation sind zusätzlich einzuplanen.

| Person | Rolle | Planstunden | Vorgesehener Beitrag |
| --- | --- | ---: | --- |
| Tiger | Product Owner | 2 | Prioritäten und Akzeptanzkriterien prüfen, eine kleine Abnahme-/Testaufgabe übernehmen |
| Diego | Scrum Master | 2 | Board/Blocker führen und eine Integrations- oder Dokumentationsaufgabe übernehmen |
| Lorik | Developer | 9 | Backend-Grundgerüst und Konto-/Rezept-Endpunkte |
| Ahmad | Developer (QA & Testing) | 7 | Testfälle, Berechtigungs- und Integrationstests; Code-Reviews |
| Emanuel | Developer | 12 | Frontend-Grundgerüst, Formulare/Ansichten, Schnittstellenabstimmung |
| **Gesamt** | | **32** | |

## Sprint-Backlog-Vorschlag

| Reihenfolge | Issue/Task | SP | Planstunden (Team) | Geplanter Nachweis |
| ---: | --- | ---: | ---: | --- |
| 1 | Grundgerüst und Startanleitung | – | 4 | Anwendung startet mit dokumentiertem Befehl |
| 2 | Frontend-/Backend-Schnittstelle abstimmen | – | 2 | Gemeinsame Felder und Endpunkte festgelegt |
| 3 | [#11 Registrierung](https://github.com/SincererFoil/Modul_426/issues/11) | 3 | 3 | Gültige/ungültige Eingaben, Hash und eindeutige E-Mail geprüft |
| 4 | [#13 Anmeldung](https://github.com/SincererFoil/Modul_426/issues/13) | 5 | 7 | Gültige und ungültige Sitzung geprüft |
| 5 | [#14 Abmeldung](https://github.com/SincererFoil/Modul_426/issues/14) | 2 | 2 | Sitzung und Cookie nach Logout ungültig |
| 6 | [#1 Privates Rezept](https://github.com/SincererFoil/Modul_426/issues/1) | 5 | 6 | Pflichtfelder, Eigentümer und private Speicherung geprüft |
| 7 | [#15 Eigene Rezepte](https://github.com/SincererFoil/Modul_426/issues/15) | 3 | 3 | Eigene Liste und Zugriff mit zwei Konten geprüft |
| 8 | Integration, Tests und Reviewvorbereitung | – | 5 | Lauffähiges Inkrement und Testnachweise |

**Gesamtvorschlag:** 18 SP und 32 Teamstunden. Die Story Points aus den Issues sind relative Grössen; die Stunden sind getrennte Planwerte für Umsetzung, Test und Review. Der Vorschlag wird nur ins Sprint-Backlog übernommen, soweit die reale Restkapazität bis zum 31.12. reicht. Bei weniger Zeit bleiben die letzten Stories im Product Backlog und das Sprintziel wird entsprechend verkleinert. Das Board und der Milestone bilden den verbindlichen Stand ab.

## Ablauf und Abnahme

- Vor dem Start: Die fünf Issues gegen ihre Akzeptanzkriterien prüfen, Tasks erstellen und Zuständigkeiten im Board setzen.
- Zu Beginn gemeinsamer Arbeitssitzungen: kurzes Daily Scrum; Hindernisse und nächste Schritte festhalten.
- Am Sprintende: Nur Stories vorführen, die die [Definition of Done in der Teamvereinbarung](../team-vereinbarung.md#definition-of-done) erfüllen. Unerledigte Punkte und Feedback im Backlog nachführen.
- Anschliessend: Retrospektive mit einer überprüfbaren Verbesserung für Sprint 2.

Die Details zu Priorität und Aufwand stehen im [Product-Backlog-PR #23](https://github.com/SincererFoil/Modul_426/pull/23); die Produktvision im [Projektantrag](../projektantrag.md).
