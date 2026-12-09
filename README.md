# Digitale Rezeptliste – Modul 426

Eine Webanwendung zum Speichern eigener Rezepte und zum Entdecken öffentlicher Rezepte. Private Rezepte sind nur für ihre Besitzer sichtbar.

## Stand

Planung und Product Backlog sind vorhanden. Die Anwendung ist noch nicht implementiert. Die hier dokumentierten Arbeitsschritte sind eine Vorlage zur Abstimmung im Team, keine bereits erledigten Arbeiten.

## Einstieg für das Team

1. [Projektantrag](docs/projektantrag.md) und [Product Backlog](../../issues) lesen.
2. [Planung und Schätzung](docs/planung.md) im Team prüfen: Kapazität, Prioritäten, Verantwortliche und Sprintziel festlegen.
3. [Definition of Done](docs/definition-of-done.md) und [User-Story-Vorlage](.github/ISSUE_TEMPLATE/user-story.md) verwenden.
4. [Teamvereinbarung in PR #20](../../pull/20) gemeinsam prüfen. Nach Review und Merge ist sie unter `docs/team-vereinbarung.md` verfügbar.
5. Ein Issue übernehmen, Branch `feature/issue-XX-kurzname` erstellen, eine kleine Änderung committen und einen Pull Request mit Issue-Link und Prüfschritten öffnen. Eine andere Person reviewt.

## Vorgeschlagener technischer Aufbau

| Teil | Technologie | Aufgabe |
| --- | --- | --- |
| Frontend | Angular / TypeScript | Ansichten und Formulare |
| Backend | Spring Boot / Java | REST-API und Zugriffsprüfung |
| Datenbank | MySQL / Spring Data JPA | Nutzer und Rezepte |

Das gemeinsame API-Datenformat wird vor paralleler Implementierung festgelegt. Start- und Build-Befehle werden ergänzt, sobald der erste lauffähige Stand gemergt ist.

## Produktumfang

Sprint 1 soll Anmeldung und private Rezepte abdecken; Sprint 2 die Freigabe und Ansicht öffentlicher Rezepte. Die übrigen Stories sind Optionen im Product Backlog. Welche Stories tatsächlich in einen Sprint passen, entscheidet das Team anhand der verfügbaren Zeit und dokumentiert es im Sprint Planning.
