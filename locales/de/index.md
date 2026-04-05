# Architecture Decision Records auf Deutsch

Ein **Architecture Decision Record** (ADR) ist ein Dokument, das eine wichtige Architekturentscheidung zusammen mit ihrem Kontext und ihren Konsequenzen festhaelt.

## Inhalte

* [Was ist ein Architecture Decision Record?](documents/what-is-an-architecture-decision-record/)
* [Wie man mit ADRs beginnt](documents/how-to-start-using-adrs/)
* [Wie man mit ADRs und Werkzeugen beginnt](documents/how-to-start-using-adrs-with-tools/)
* [Wie man mit ADRs und Git beginnt](documents/how-to-start-using-adrs-with-git/)
* [Dateinamen-Konventionen](documents/file-name-conventions-for-adrs/)
* [Hinweise zum Schreiben guter ADRs](documents/suggestions-for-writing-good-adrs/)
* [Vorlagen fuer Entscheidungsdokumente](templates/)
* [Team-Hinweise fuer ADRs](documents/teamwork-advice-for-adrs/)
* [Fragen fuer Teamarbeit mit ADRs](documents/teamwork-questions-for-adrs/)
* [Fitness Functions fuer Decisions as Code](documents/fitness-functions-for-decisions-as-code/)

## Vorlagen

* [Vorlage nach Jeff Tyree und Art Akerman](templates/decision-record-template-by-jeff-tyree-and-art-akerman/)
* [Vorlage nach Michael Nygard](templates/decision-record-template-by-michael-nygard/)
* [Vorlage nach EdgeX](templates/decision-record-template-by-edgex/)
* [Vorlage nach arc42](templates/decision-record-template-by-arc42/)
* [Vorlage fuer das Alexandrian Pattern](templates/decision-record-template-for-alexandrian-pattern/)
* [Vorlage fuer Business Cases](templates/decision-record-template-for-business-case/)
* [Vorlage des MADR-Projekts](templates/decision-record-template-of-the-madr-project/)
* [Vorlage mit Planguage](templates/decision-record-template-using-planguage/)
* [Weitere Vorlagen](templates/)

## Beispiele

* [CSS-Framework](examples/css-framework/)
* [Konfiguration per Umgebungsvariable](examples/environment-variable-configuration/)
* [Metriken, Monitore, Alerts](examples/metrics-monitors-alerts/)
* [Microsoft Azure DevOps](examples/microsoft-azure-devops/)
* [Monorepo vs. Multirepo](examples/monorepo-vs-multirepo/)
* [Programmiersprachen](examples/programming-languages/)
* [Secrets Storage](examples/secrets-storage/)
* [Zeitstempelformat](examples/timestamp-format/)
* [Weitere Beispiele](examples/)

## Was ist ein ADR?

Ein **Architecture Decision Record** (ADR) ist ein Dokument, das eine wichtige Architekturentscheidung zusammen mit ihrem Kontext und ihren Konsequenzen festhaelt.

Eine **Architecture Decision** (AD) ist eine Entwurfsentscheidung in der Softwareentwicklung, die eine wesentliche Anforderung adressiert.

Ein **Architecture Decision Log** (ADL) ist die Sammlung aller ADRs, die fuer ein bestimmtes Projekt oder eine Organisation erstellt und gepflegt werden.

Eine **architecturally significant requirement** (ASR) ist eine Anforderung, die messbare Auswirkungen auf die Architektur eines Softwaresystems hat.

All diese Begriffe gehoeren zum Themenfeld **Architecture Knowledge Management** (AKM).

## Wie man mit ADRs beginnt

Wenn ihr mit ADRs starten wollt, sprecht im Team ueber diese Bereiche:

Identifikation von Entscheidungen:

* Wie dringend und wie wichtig ist die AD?
* Muss sie jetzt getroffen werden, oder kann sie warten, bis mehr bekannt ist?
* Welche Erfahrung, Methoden und Praktiken helfen bei der Einordnung?
* Gibt es eine Aufgabenliste fuer Entscheidungen, die das Produkt-Backlog ergaenzt?

Entscheidungsfindung:

* Welche allgemeinen oder architekturspezifischen Methoden nutzt ihr?
* Wie trefft ihr Gruppenentscheidungen nachvollziehbar?

Umsetzung und Durchsetzung:

* Wie werden Entscheidungen an Stakeholder kommuniziert und von ihnen akzeptiert?
* Wie spiegeln sich Entscheidungen in Coding-Stil, Reviews und Evolution des Systems?

Dokumentation:

* Welche Vorlagen und Werkzeuge passen zu eurem Team?

Mehr dazu: [Wie man mit ADRs beginnt](documents/how-to-start-using-adrs/)

## Hinweise fuer gute ADRs

Merkmale eines guten ADR:

* Es erklaert die Begruendung hinter der Entscheidung.
* Es behandelt genau eine wesentliche Entscheidung.
* Es macht zeitliche Aenderungen sichtbar, etwa mit Datumsangaben.
* Es wird nicht stillschweigend ueberschrieben, sondern ergaenzt oder durch ein neues ADR ersetzt.

Wichtige Abschnitte:

* **Kontext**: organisatorische Situation, Ziele, relevante Randbedingungen
* **Entscheidung**: was konkret beschlossen wurde
* **Konsequenzen**: was dadurch einfacher, schwieriger oder noetig wird

Mehr dazu: [Hinweise zum Schreiben guter ADRs](documents/suggestions-for-writing-good-adrs/)

## Teamarbeit mit ADRs

ADRs funktionieren am besten, wenn sie echte Teamkommunikation unterstuetzen und nicht nur Pflichtdokumentation sind.

Praktische Fragen sind unter anderem:

* Wer darf ein ADR erstellen?
* Wann lohnt sich ein ADR und wann nicht?
* Wie sieht der Lebenszyklus eines ADR aus?
* Welche Rollen, Verantwortlichkeiten und Governance-Regeln gelten?

Mehr dazu:

* [Team-Hinweise fuer ADRs](documents/teamwork-advice-for-adrs/)
* [Fragen fuer Teamarbeit mit ADRs](documents/teamwork-questions-for-adrs/)

## Orientierung

* [Dokumenten-Uebersicht](documents/)
* [Vorlagen-Uebersicht](templates/)
* [Beispiel-Uebersicht](examples/)

## Hinweis

Die deutsche Locale ist als praktische Arbeitsuebersetzung fuer Dokumente, Vorlagen und Beispiele aufgebaut. Das englische Original bleibt weiterhin die groesste und aktuellste Referenzsammlung:

* [Alle englischen Inhalte](../en/)
