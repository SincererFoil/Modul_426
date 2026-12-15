# Epics – Digitale Rezeptliste

Ein Epic fasst zusammengehörige User Stories zusammen. Die [bestehenden Issues](https://github.com/SincererFoil/Modul_426/issues) bleiben für Akzeptanzkriterien, Schätzung und Abnahme massgeblich. Diese Übersicht dient dem Product Owner als Grundlage für Epic-Issues mit der Vorlage aus PR #22.

## E1 – Konto und Zugriff

**Ziel:** Ein Mitglied kann ein Konto erstellen, sich anmelden und abmelden; private Funktionen verlangen eine gültige Sitzung.

**Stories:** [#11](https://github.com/SincererFoil/Modul_426/issues/11) Registrierung, [#13](https://github.com/SincererFoil/Modul_426/issues/13) Anmeldung, [#14](https://github.com/SincererFoil/Modul_426/issues/14) Abmeldung. **Reihenfolge:** Registrierung vor Anmeldung, Anmeldung vor Abmeldung.

**Epic-Abnahme:** Die Stories sind gemäss ihren Issue-Kriterien getestet; nach dem Logout wird eine geschützte Anfrage abgewiesen.

## E2 – Eigene Rezepte

**Ziel:** Mitglieder können ein Rezept zunächst privat speichern und in ihrer eigenen Sammlung wiederfinden.

**Sprint-1-Stories:** [#1](https://github.com/SincererFoil/Modul_426/issues/1) und [#15](https://github.com/SincererFoil/Modul_426/issues/15). **Voraussetzung:** E1-Anmeldung. **Später im Backlog:** [#9](https://github.com/SincererFoil/Modul_426/issues/9), [#3](https://github.com/SincererFoil/Modul_426/issues/3), [#7](https://github.com/SincererFoil/Modul_426/issues/7).

**Epic-Abnahme für das erste Inkrement:** Ein Konto speichert und sieht sein privates Rezept; ein anderes Konto und ein Gast erhalten keine privaten Details. Nachrangige Funktionen bleiben eigene Backlog-Stories.

## E3 – Öffentliche Rezepte

**Ziel:** Ein Eigentümer wählt die Sichtbarkeit; Gäste sehen nur freigegebene Rezepte.

**Sprint-2-Kandidaten:** [#12](https://github.com/SincererFoil/Modul_426/issues/12), [#4](https://github.com/SincererFoil/Modul_426/issues/4), [#2](https://github.com/SincererFoil/Modul_426/issues/2). **Voraussetzung:** E2. **Später im Backlog:** [#6](https://github.com/SincererFoil/Modul_426/issues/6), [#5](https://github.com/SincererFoil/Modul_426/issues/5), [#10](https://github.com/SincererFoil/Modul_426/issues/10), [#8](https://github.com/SincererFoil/Modul_426/issues/8) Portionen (setzt öffentliche Detailansicht voraus).

**Epic-Abnahme für das zweite Inkrement:** Ein öffentliches Rezept erscheint in Liste und Detailansicht ohne Anmeldung; ein privates Rezept erscheint dort nicht.

Der Product Owner legt fest, ob die späteren Stories als Erweiterungen dieser Epics oder als eigene Epics geführt werden. Ein Epic wird nicht allein wegen einer fertigen Teilmenge geschlossen; sein zugesagter Umfang muss sichtbar sein.
