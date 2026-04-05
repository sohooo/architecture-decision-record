# Programmiersprachen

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

Wir muessen Programmiersprachen fuer unsere Software auswaehlen. Wir haben zwei Hauptbedarfe: eine Frontend-Sprache fuer Webanwendungen und eine Backend-Sprache fuer Serveranwendungen.

### Entscheidung

Wir waehlen TypeScript fuer das Frontend.

Wir waehlen Rust fuer das Backend.

### Status

Entschieden. Wir bleiben offen fuer neue Alternativen, falls sich geeignete Optionen ergeben.

## Details

### Annahmen

Die Frontend-Anwendungen sind typisch:

  * typische Nutzende und Interaktionen

  * typische Browser und Systeme

  * typische Entwicklungs- und Deployment-Ablaufe

Die Frontend-Anwendungen werden sich voraussichtlich schnell weiterentwickeln:

  * Wir wollen schnelle und einfache Entwicklung, Deployments und Iterationen.

  * Wir schaetzen Nachweisbarkeit, zum Beispiel Typsicherheit, und akzeptieren etwas mehr Aufwand, um sie zu erreichen.

  * Wir brauchen keine Legacy-Kompatibilitaet.

Die Backend-Anwendungen haben ueberdurchschnittliche Anforderungen:

  * ueberdurchschnittliche Ziele bei Qualitaet, insbesondere Nachweisbarkeit, Zuverlaessigkeit und Sicherheit

  * ueberdurchschnittliche Ziele fuer nahezu Echtzeitverhalten, also keine Pausen durch Garbage Collection einer virtuellen Maschine

  * ueberdurchschnittliche Ziele fuer funktionale Programmierung, insbesondere bei Parallelisierung, Multi-Core-Verarbeitung und Speichersicherheit

Wir akzeptieren langsamere Compile-Zeiten zugunsten von Sicherheit zur Compile-Zeit und Geschwindigkeit zur Laufzeit.

### Randbedingungen

Wir haben eine starke Randbedingung fuer Sprachen, die gut mit Funktionsdiensten grosser Cloud-Anbieter wie Amazon Lambda nutzbar sind.

### Positionen

Wir haben diese Sprachen betrachtet:

  * C

  * C++

  * Clojure

  * Elixir

  * Erlang

  * Elm

  * Flow

  * Go

  * Haskell

  * Java

  * JavaScript

  * Kotlin

  * Python

  * Ruby

  * Rust

  * TypeScript

### Argumentation

Kurze Einschaetzung pro Sprache:

  * C: abgelehnt wegen geringer Sicherheit; Rust kann fast alles besser.

  * C++: abgelehnt, weil die Sprache zu unaufgeraeumt ist; Rust kann fast alles besser.

  * Clojure: exzellente Modellierung, beste Lisp-Approximation, starke JVM-Laufzeit.

  * Elixir: exzellente Laufzeit inklusive Deployment und Nebenlaeufigkeit, sehr gute Developer Experience, aber kleineres Oekosystem.

  * Erlang: exzellente Laufzeit inklusive Deployment und Nebenlaeufigkeit, aber anspruchsvollere Developer Experience und kleineres Oekosystem.

  * Elm: sehr vielversprechend; IBM veroeffentlicht grosse Fallstudien mit guten Ergebnissen; kleineres Oekosystem.

  * Flow: interessante Verbesserung gegenueber JavaScript; allerdings bewegt sich die Community davon weg.

  * Go: exzellente Developer Experience und Nebenlaeufigkeit, aber eine Historie schlechter Sprachentscheidungen.

  * Haskell: beste funktionale Sprache; kleinere Entwicklergemeinschaft; noch nicht genug veroeffentlichte Produktionserfolge.

  * Java: exzellente Laufzeit und exzellentes Oekosystem, aber unterdurchschnittliche Developer Experience.

  * JavaScript: wahrscheinlich die populaerste Sprache ueberhaupt; extrem breites Oekosystem.

  * Kotlin: behebt vieles an Java; starke Rueckendeckung durch JetBrains; gute dokumentierte Migrationen von Java.

  * Python: sehr populaer fuer Systemadministration, starke Analytics-Werkzeuge, gute Web-Frameworks, aber von Google fuer viele Faelle zugunsten von Go verlassen.

  * Ruby: hervorragende Developer Experience, starke Web-Frameworks, sehr angenehme Community, aber langsam und etwas schwer zu paketieren.

  * Rust: sehr starke neue Sprache mit Fokus auf Zero-Cost-Abstraktionen und Nebenlaeufigkeit; aber kleineres Oekosystem und bewusste Einschraenkungen bei manchen Compiler-Beschleunigungen, etwa bei direktem Speicherzugriff.

  * TypeScript: fuegt JavaScript Typen hinzu, hat einen starken Transpiler, wird zunehmend als Ziel fuer Migrationen aus JavaScript gesehen und hat starke Unterstuetzung von Microsoft.

Wir haben entschieden, dass virtuelle Maschinen mit ihren Trade-offs fuer uns im Moment keinen zwingenden Mehrwert liefern.

Wir sehen zwei uebergreifende Treiber fuer unsere Kernentscheidung:

  * Fuer maximale Laufzeitgeschwindigkeit und den direktesten Systemzugriff wuerden wir JavaScript und C waehlen.

  * Fuer fast maximale Laufzeitgeschwindigkeit und fast ebenso direkten Systemzugriff waehlen wir TypeScript und Rust.

Positive Erwaehnungen gehen an VM-Sprachen und Web-Frameworks, die wir waehlen wuerden, wenn wir bewusst auf eine VM setzen wollten:

  * Clojure und Luminus

  * Java und Spring

  * Elixir und Phoenix

### Implikationen

Frontend-Entwicklerinnen und -Entwickler muessen TypeScript lernen. Das duerfte leicht fallen, wenn bisher vor allem JavaScript genutzt wurde.

Backend-Entwicklerinnen und -Entwickler muessen Rust lernen. Das duerfte mit C oder C++ als Vorerfahrung moderat schwierig sein und mit Java, Python, Ruby oder anderen speicherverwalteten Sprachen eher anspruchsvoll.

TypeScript und Rust sind beide noch vergleichsweise jung. Deshalb fehlt in vielen Werkzeugen noch Dokumentation fuer diese Sprachen. Beispielsweise muss unsere DevOps-Pipeline fuer diese Sprachen eingerichtet werden, waehrend viele evaluierte Werkzeuge noch keine Standardbeispiele dafuer haben.

Die Compile-Zeiten fuer TypeScript und Rust sind relativ langsam. Das kann teilweise an der Neuheit der Sprachen liegen. Wir sollten pruefen, wie sich langsame Builds abmildern lassen, etwa durch Compile-on-Demand oder parallele Kompilierung.

IDE-Unterstuetzung ist noch nicht ueberall erstklassig. JetBrains verkauft zum Beispiel PyCharm mit starker Python-Unterstuetzung, aber keine dedizierte IDE mit gleichwertiger Rust-Unterstuetzung; stattdessen gibt es ein Rust-Plugin mit nur teilweiser Unterstuetzung.

## Bezug

### Verwandte Entscheidungen

Wir werden Oekosystem-Entscheidungen an diesen Sprachen ausrichten.

Beispielsweise wollen wir eine IDE mit guten Faehigkeiten fuer diese Sprachen waehlen.

Ebenso ist es wahrscheinlicher, dass wir fuer das Frontend ein Web-Framework waehlen, das in Richtung TypeScript tendiert, etwa Vue, als eines, das eher auf plain JavaScript setzt, etwa React.

### Verwandte Anforderungen

Unsere gesamte Toolchain muss diese Sprachen unterstuetzen.

### Verwandte Artefakte

Wir erwarten, dass wir einige Secrets in Umgebungsvariablen exportieren werden.

### Verwandte Prinzipien

Measure twice, build once. Wir priorisieren etwas mehr Sicherheit gegenueber etwas mehr Geschwindigkeit.

Runtime is more valuable than compile time. Wir priorisieren Kundennutzung gegenueber Entwicklerkomfort beim Build.

## Notizen

Beliebige Notizen hier.
