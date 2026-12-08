# Projektantrag: Digitale-Rezeptliste
 
## Team
 
| Name | Rolle | GitHub |
|---|---|---|
| Tiger Burkhart | Product Owner | https://github.com/TigerBurkhart |
| Diego Chervet | Scrum Master | https://github.com/Diego7637 |
| Lorik Demelezi | Developer | https://github.com/lorik-csbe |
| Ahmad Jafari | Developer (QA & Testing) | https://github.com/DaisyyCode |
| Emanuel Bertuzzo | Developer | https://github.com/SincererFoil |
 
## Produktvision
 
Für Hobbyköche und Kochinteressierte, die ihre Rezepte an einem Ort speichern und mit anderen teilen möchten, ist die Digitale-Rezeptliste eine Webseite zum Erfassen und Verwalten von Rezepten. Rezepte können privat bleiben oder öffentlich geteilt werden.
 
## Problem
 
Rezepte sind oft an verschiedenen Orten gespeichert und dadurch schwer wiederzufinden. Mit unserer Webseite können Nutzer ihre eigenen Rezepte sammeln und öffentliche Rezepte von anderen entdecken.
 
## Kernfunktionen
 
| Nr. | Funktion | Priorität |
|---|---|---|
| 1 | Konto registrieren, anmelden und abmelden | hoch |
| 2 | Private Rezepte erfassen und eigene Rezepte anzeigen | hoch |
| 3 | Rezepte öffentlich stellen oder privat lassen | hoch |
| 4 | Öffentliche Rezepte anzeigen und öffnen | hoch |
| 5 | Eigene Rezepte bearbeiten und löschen | mittel |
| 6 | Öffentliche Rezepte nach Titel suchen | mittel |
| 7 | Bilder zu eigenen Rezepten hinzufügen | tief |
| 8 | Öffentliche Rezepte nach Kategorien filtern | tief |
| 9 | Rezepte als Favoriten speichern | tief |
| 10 | Zutatenmengen für andere Portionenzahlen umrechnen | tief |
 
## Sprints
 
- Sprint 1: Konto registrieren, anmelden und abmelden sowie private Rezepte erfassen und die eigenen Rezepte anzeigen.
- Sprint 2: Rezepte veröffentlichen sowie öffentliche Rezepte anzeigen und öffnen.
- Die weiteren Funktionen bleiben im Product Backlog. Wir nehmen sie dazu, wenn die geplanten Funktionen fertig sind.
 
## Technologie
 
- Sprachen: HTML, CSS, TypeScript, Java
- Frameworks: Angular, Spring Boot
- Datenhaltung: MySQL-Datenbank mit Spring Data JPA
- Hosting: Self-Hosting
 
## Risiken
 
- Wir haben wenig Zeit. Deshalb setzen wir zuerst die Funktionen aus den beiden Sprints um.
- Frontend und Backend müssen dieselben Daten erwarten. Wir legen die benötigten API-Endpunkte und Daten gemeinsam fest, bevor wir sie umsetzen.
- Wenn mehrere Personen am gleichen Code arbeiten, kann es Konflikte geben. Wir teilen die Aufgaben auf und prüfen Änderungen über Pull Requests.
- Private Rezepte dürfen nur ihre Besitzer sehen. Das prüfen wir beim Testen besonders.
- Der Bilder-Upload könnte mehr Zeit benötigen. Er bleibt deshalb vorerst im Product Backlog.