# Konfiguration per Umgebungsvariable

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

Wir wollen unsere Anwendungen jenseits von Artefakten, Binaries oder Quellcode konfigurierbar machen, so dass sich ein Build je nach Deployment-Umgebung unterschiedlich verhalten kann.

  * Dazu wollen wir Konfiguration ueber Umgebungsvariablen einsetzen.

  * Wir wollen die Konfiguration ueber Dateien verwalten, die wir versionieren koennen.

  * Wir wollen eine gute Developer Experience bieten, etwa dadurch, dass klar ist, was konfigurierbar ist und welche Defaults gelten.

### Entscheidung

Wir entscheiden uns fuer `.env`-Dateien zusammen mit einer Default-Datei und einer Schema-Datei.

### Status

Entschieden. Offen fuer neue Moeglichkeiten, wenn sie sich als sinnvoll erweisen.

## Details

### Annahmen

Wir bevorzugen die Trennung von Anwendungscode und Umgebungscode. Wir gehen davon aus, dass sich die Anwendung in verschiedenen Umgebungen unterschiedlich verhalten muss, zum Beispiel in Entwicklung, Test, Demo oder Produktion.

Wir orientieren uns an der Branchenpraxis der "12 Factor App" und noch staerker an der verwandten Praxis der "15 Factor App".

Viele unserer frueheren Projekte haben die Konvention einer `.env`-Datei oder eines aehnlichen `.env`-Verzeichnisses genutzt. Ueblich ist dabei, diese Dateien nicht direkt in die Versionsverwaltung einzuchecken, sondern sie ueber andere Wege auszubringen, zu versionieren und zu verwalten.

### Randbedingungen

Wir wollen Geheimnisse aus unserem SCM- beziehungsweise VCS-System heraushalten.

Wir wollen kompatibel mit gaengigen Frameworks und Bibliotheken bleiben. Node.js hat zum Beispiel mit `dotenv` ein etabliertes Modul zum Laden von Umgebungsvariablen.

### Positionen

Wir haben einige Ansaetze betrachtet:

  * Konfiguration in der Anwendung speichern, zum Beispiel in einer Datei `config.js`

  * Konfiguration in der Umgebung speichern, zum Beispiel in einer Datei `.env`

  * Konfiguration aus einem bekannten Ort abrufen, zum Beispiel von einem Lizenzserver

### Argumentation

Wir haben den Ansatz mit einer `.env`-Datei gewaehlt, weil:

  * er auch bei Expertinnen und Experten weit verbreitet ist

  * er dem Muster von `.env`-Dateien folgt, das unsere Teams in vielen Projekten erfolgreich eingesetzt haben

  * er einfach ist. Fuer den Moment akzeptieren wir die damit verbundenen Trade-offs, etwa fehlende Audit-Faehigkeiten im Vergleich zu einem Ansatz mit Lizenzserver.

### Implikationen

Wir muessen eine saubere Trennung zwischen oeffentlicher Umgebungsvariablen-Konfiguration und echter Secret-Verwaltung finden.

## Bezug

### Verwandte Entscheidungen

Wir erwarten, dass alle unsere Anwendungen diesen Ansatz verwenden.

Wir planen, Anwendungen mit weniger leistungsfaehigen Loesungen zu modernisieren, zum Beispiel solche mit hartkodierter Konfiguration im Binary oder Quellcode.

Anwendungen mit leistungsfaehigeren Ansaetzen, etwa ueber einen Lizenzserver, lassen wir zunaechst unveraendert.

### Verwandte Anforderungen

Wir werden DevOps-Faehigkeiten rund um diese Dateien ergaenzen, einschliesslich Hooks, Tests und Continuous Integration.

Wir muessen alle Entwicklerinnen und Entwickler im Team auf diese Entscheidung schulen.

### Verwandte Artefakte

Jeder Deployment-Bereich benoetigt seine eigene `.env`-Datei und zugehoerige Dateien.

### Verwandte Prinzipien

Leicht reversibel.

## Notizen

Beispieldatei `.env`:

```env
NAME=Alice Anderson
EMAIL=alice@example.com
```

Beispieldatei `.env.defaults`:

```env
NAME=Joe Doe
EMAIL=joe@example.com
```

Beispieldatei `.env.schema` nur mit den Schluesseln:

```env
NAME
EMAIL
```
