# Monorepo vs. Multirepo

Inhalt:

* [Zusammenfassung](#zusammenfassung)
  * [Thema](#thema)
  * [Entscheidung](#entscheidung)
  * [Status](#status)
* [Details](#details)
  * [Annahmen](#annahmen)
  * [Randbedingungen](#randbedingungen)
  * [Positionen](#positionen)
  * [Argumentation](#argumentation)
  * [Implikationen](#implikationen)
* [Bezug](#bezug)
  * [Verwandte Entscheidungen](#verwandte-entscheidungen)
  * [Verwandte Anforderungen](#verwandte-anforderungen)
  * [Verwandte Artefakte](#verwandte-artefakte)
  * [Verwandte Prinzipien](#verwandte-prinzipien)
* [Notizen](#notizen)

## Zusammenfassung

### Thema

Unser Projekt umfasst die Entwicklung von drei grossen Software-Kategorien:

  * Frontend-GUIs
  * Middleware-Services
  * Backend-Server

Als Versionsverwaltung fuer unseren Quellcode verwenden wir Git.

Wir muessen entscheiden, wie wir Git nutzen, um unseren Code zu organisieren.

Die oberste Entscheidungsebene lautet "Monorepo", "Polyrepo" oder "Hybrid":

  * Monorepo bedeutet, dass wir alle Teile in ein grosses Repository legen
  * Polyrepo bedeutet, dass jedes Teil sein eigenes Repository hat
  * Hybrid bedeutet eine Mischung aus Monorepo und Polyrepo

Mehr dazu unter <https://github.com/joelparkerhenderson/monorepo-vs-polyrepo>

### Entscheidung

Monorepo, wenn Organisation, Team oder Projekt relativ klein sind und schnelle Iteration wichtiger ist als langfristige Stabilitaet.

Polyrepo, wenn Organisation, Team oder Projekt relativ gross sind und Stabilitaet wichtiger ist als schnelle Iteration.

### Status

Entschieden. Offen fuer eine Neubewertung, falls neue Werkzeuge zur Verwaltung von Mono- oder Polyrepos verfuegbar werden.

## Details

### Annahmen

Der gesamte Code, den wir entwickeln, gehoert zu den Angeboten einer einzelnen Organisation und ist nicht auf allgemeine oeffentliche Beteiligung ausgelegt.

### Randbedingungen

Die Randbedingungen sind unter <https://github.com/joelparkerhenderson/monorepo-vs-polyrepo> gut dokumentiert.

### Positionen

Wir haben Monorepos im Stil von Google, Facebook und aehnlichen Unternehmen betrachtet. Wir gehen davon aus, dass moegliche Skalierungsprobleme eines Monorepos noch weit in der Zukunft liegen und wir bis dahin vergleichbare Praktiken wie diese Unternehmen uebernehmen koennen.

Wir haben Polyrepos im Stil typischer Git-Open-Source-Projekte wie Android oder React betrachtet. Diese erscheinen uns als beste Wahl fuer breite oeffentliche Beteiligung und fuer einzelne, unabhaengig nutzbare Projekte.

### Argumentation

Wenn Organisation, Team oder Projekt relativ klein sind, waehlen wir Monorepo, weil schnelle Iteration deutlich wichtiger ist als das Absichern langfristiger Stabilitaet.

Wenn Organisation, Team oder Projekt relativ gross sind, waehlen wir Polyrepo, weil langfristige Stabilitaet deutlich wichtiger ist als schnelle Iteration.

### Implikationen

Falls bereits eine CI- und CD-Pipeline existiert, muessen wir sie moeglicherweise anpassen, um mehrere Projekte innerhalb eines Repositories zu testen.

CI und CD koennen bei einem Monorepo laenger fuer einen Voll-Build brauchen, weil mehrere oder alle Projekte im Repository gebaut werden.

Wenn eine Organisation, ein Team oder ein Projekt waechst, wird ein Monorepo irgendwann Skalierungsprobleme zeigen.

Diese Skalierungsprobleme koennen einen Uebergang zu einem Polyrepo zunehmend attraktiv machen.

Der Wechsel von Monorepo zu Polyrepo ist eine groessere DevOps-Aufgabe und muss geplant, gesteuert und technisch umgesetzt werden.

## Bezug

### Verwandte Entscheidungen

Wir werden weitere Entscheidungen zu Werkzeugen treffen, die Mono- oder Polyrepos unterstuetzen, etwa Google Bazel oder Lyft Refactorator.

### Verwandte Anforderungen

Wir muessen die CI- und CD-Pipeline so entwickeln, dass sie gut mit Git funktioniert.

### Verwandte Artefakte

Wir erwarten zusammenhaengende Artefakte fuer Provisioning, Konfigurationsmanagement, Testing und aehnliche DevOps-Bereiche.

### Verwandte Prinzipien

Leicht reversibel. Wenn sich das Monorepo in der Praxis nicht bewaehrt oder von der Fuehrung nicht gewuenscht ist, koennen wir vergleichsweise einfach zu einem Polyrepo wechseln.

Customer Obsession. Wir wollen das Projekt schnell in die Haende der Kundschaft bringen und glauben, dass uns ein Monorepo schneller dorthin bringt als ein Polyrepo.

Think big. Google und Facebook vertreten Monorepos sehr deutlich, weil sich Kernangebote damit gemeinsam entwickeln, testen und deployen lassen.

## Notizen

Weitere Notizen hier.
