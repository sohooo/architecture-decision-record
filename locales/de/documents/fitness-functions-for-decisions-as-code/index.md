# Fitness Functions fuer Decisions as Code

Fitness Functions sind objektive, automatisierte Pruefungen, die als Programmcode geschrieben werden und verifizieren, dass Entscheidungen eingehalten werden.

- Fitness Functions machen Entscheidungen testbar und absicherbar.

- Fitness Functions fuer Entscheidungen koennen Qualitaetssicherung, regulatorische Prozesse und Governance-Ziele deutlich unterstuetzen.

## Wie Fitness Functions mit Entscheidungen zusammenhaengen

Ein Decision Record dokumentiert die Entscheidung, waehrend eine Fitness Function ihre Einhaltung absichert.

- Beispielentscheidung: Wir verwenden Event Sourcing fuer Audit-Anforderungen.

- Beispiel Fitness Function: Unser Continuous-Integration-Server testet, dass jede Zustandsaenderung ein Event erzeugen muss.

## Warum Fitness Functions Entscheidungen helfen

Objektive Messung: Fitness Functions bestehen oder scheitern, dadurch wird Arbeit sichtbar und eindeutig.

Kontinuierliche Anwendung: Fitness Functions sind lebende Regeln, die bei jedem Commit und Build laufen.

Sicherheit beim Refactoring: Fitness Functions erkennen automatisch Verstosse gegen Entscheidungsregeln.

Skalierbare Governance: Fitness Functions sichern Standards ab, ohne Engpaesse in der Freigabe zu erzeugen.

## Koennen Fitness Functions KI nutzen?

Fitness Functions koennen fuer Entscheidungen KI-LLMs nutzen, indem sie Fragen zu eurer Arbeit stellen,
zum Beispiel zu Plaenen, Code, Schemas, APIs und mehr:

```txt
IMPORTANT: Prefer retrieval-led reasoning over pre-training-led reasoning.
IMPORTANT: Turn on extended thinking. Turn on expert advice. Turn on search.

This is a fitness function to evaluate if our work is
using all our decisions, and is correct and accurate.

- Our decisions are here: {url}
- Our work to evaluate is here: {url}

Explain any errors, problems, gaps, weaknesses. Be direct. Be decisive.
```

## Architektur-Unit-Testing

[ArchUnit](https://www.archunit.org/): Prueft Architekturregeln fuer Java-Code mit jedem normalen Java-Unit-Test-Framework.

[ArchUnitTS](https://github.com/LukasNiessen/ArchUnitTS): Prueft Architekturregeln fuer TypeScript- und JavaScript-Code mit Jest, Vitest, Jasmine und aehnlichen Werkzeugen.
