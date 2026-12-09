# Definition of Done

Eine User Story ist erst **Done**, wenn alle folgenden Bedingungen erfüllt sind. Die Akzeptanzkriterien stehen zusätzlich im jeweiligen Issue. Offene Punkte bleiben sichtbar; sie werden nicht allein durch einen Merge erledigt.

- [ ] Alle Akzeptanzkriterien der Story sind umgesetzt. Insbesondere sind private Rezepte nur für ihre Besitzer lesbar und änderbar, falls die Story private Daten betrifft.
- [ ] Die Akzeptanzkriterien sind geprüft: automatisierte Tests oder konkrete manuelle Prüfschritte mit Ergebnis im PR. Fehlerfälle sind ebenfalls geprüft.
- [ ] Frontend und Backend verwenden dasselbe vereinbarte Datenformat; relevante Eingaben werden validiert.
- [ ] Die Änderung ist verständlich benannt und enthält keine bekannten kaputten Abläufe. Die Anwendung startet mit den dokumentierten Befehlen und betroffene Tests laufen.
- [ ] Der PR verlinkt das Issue (z. B. `Closes #11`), beschreibt Änderung und Prüfschritte. Eine **andere Person** hat den PR geprüft und freigegeben.
- [ ] Der PR ist in `main` gemergt; das Issue ist geschlossen und die Story im Board als Done markiert.

## Wenn etwas nicht erfüllt ist

Die Story bleibt in Arbeit oder wird mit offenem Rest als neues, verlinktes Issue neu geplant. Beim Sprint Review werden nur Stories als fertig gezeigt, die diese Liste erfüllen. Die verantwortliche Person dokumentiert Blocker frühzeitig im Issue und meldet sie im Scrum.

## Gültigkeit

Dieser Vorschlag wird im Team besprochen und nach Freigabe für beide Sprints verwendet. Die Teamvereinbarung in PR #20 enthält bereits eine kurze Definition of Done; nach ihrem Merge soll sie auf diese ausführliche Fassung verweisen, damit es nur eine massgebliche Liste gibt.
