# Zeitstempelformat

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

Wir wollen nachvollziehen koennen, wann Dinge passieren, und dafuer Zeitstempel mit einem konsistenten Format verwenden, das ueber unsere eigenen Systeme und Dritt-Systeme hinweg gut funktioniert.

Wir arbeiten mit Systemen, die unterschiedliche Zeitstempelformate haben:

* JSON-Nachrichten haben kein eingebautes Zeitstempelformat. Deshalb muessen wir festlegen, wie ein Zeitstempel in einen String und ein String wieder in einen Zeitstempel umgewandelt wird.

* Manche Anwendungen verwenden lokale Zeit statt UTC. Das kann fuer Projekte nuetzlich sein, die sich an lokaler Zeit orientieren muessen.

* Manche Systeme unterscheiden sich bei der benoetigten oder unterstuetzten Genauigkeit, etwa Sekunden, Millisekunden oder Nanosekunden. Das Linux-Kommando `date` arbeitet zum Beispiel standardmaessig mit Sekunden, waehrend die Nasdaq Boerse standardmaessig Nanosekunden will.

### Entscheidung

Wir waehlen den Standard ISO 8601 mit Nanosekunden-Genauigkeit, konkret `YYYY-MM-DDTHH:MM:SS.NNNNNNNNNZ`.

Das Format enthaelt Jahr, Monat, Tag, Stunde, Minute, Sekunde, Nanosekunden und die Zulu-Zeitzone, also UTC beziehungsweise GMT.

### Status

Entschieden.

## Details

### Annahmen

Wir muessen mit diesen Zeitstempel-Strings umgehen koennen, also aus einem Zeitstempel einen String erzeugen und aus einem String wieder einen Zeitstempel machen.

Wir wollen ein Format, das allgemein leicht nutzbar, leicht konvertierbar und fuer Menschen gut lesbar ist.

Wir wollen kompatibel mit vielen externen Systemen sein, die wir nicht kontrollieren, zum Beispiel Analytics-Systeme, Datenbanksysteme oder Finanzsysteme.

### Randbedingungen

Einige Systeme haben Einschraenkungen bei der Zeitgenauigkeit. Das macOS-Kommando `date` kann zum Beispiel Sekunden ausgeben, aber keine Nanosekunden.

### Positionen

Wir haben verschiedene Optionen betrachtet:

* Unix-Epoch, also eine einzige fortlaufende Zahl

* Ein kompaktes Textformat `YYYYMMDDTHHMMSSNNNNNNNNN`

* Lokale Zeitzone versus UTC-Zeitzone

### Argumentation

Fuer den typischen Einsatz ist menschliche Lesbarkeit und Schreibbarkeit fuer uns wichtiger als rohe Groesse oder Geschwindigkeit.

Wir wollen fuer den Normalfall ein Format, das in maschinellen Systemen gut funktioniert und gleichzeitig manuell gut nutzbar ist, etwa fuer Beispieldaten, JSON-Ausgaben oder das Durchsuchen von Logdateien.

Fuer Sonderfaelle wie High Performance Computing erwarten wir, dass wir das Textformat bei Bedarf ohnehin in ein schnelleres internes Datumsobjekt konvertieren. Daher ist das Textformat dort weniger entscheidend.

### Implikationen

Unsere verschiedenen textuellen und zeitbezogenen Systeme werden sich auf dieses Format angleichen.

## Bezug

### Verwandte Entscheidungen

Wir moechten moeglicherweise auch Zeitdifferenzen beziehungsweise Laufzeiten leicht erfassen. Das ist mit Unix-Epoch-Zeitstempeln einfach.

### Verwandte Anforderungen

Wir muessen die Entscheidung moeglicherweise anpassen, falls sich spezielle Anforderungen an Logging-Formate ergeben, etwa fuer Splunk, Sumo oder ELK.

### Verwandte Artefakte

Sprachbibliotheken fuer Formatierung und Parsing:

  * [date-fns: Moderne JavaScript-Bibliothek fuer Datumsfunktionen](https://date-fns.org/)
  * [Chrono: Datums- und Zeitbibliothek fuer Rust](https://github.com/chronotope/chrono)

Beispiele auf Rosetta Code:

  * [System time](https://www.rosettacode.org/wiki/System_time)
  * [Date format](https://www.rosettacode.org/wiki/Date_format)
  * [Show the epoch](https://www.rosettacode.org/wiki/Show_the_epoch)

Beispiele von SixArm:

  * [now_string](https://github.com/SixArm/rosetta_code/tree/master/tasks/now_string)

### Verwandte Prinzipien

Leicht reversibel. Wir koennen vergleichsweise einfach zu einem anderen Format wechseln, etwa zu Unix-Epoch.

Vorzeitige Optimierung vermeiden. Fuer den Normalfall stoeren uns ein paar zusaetzliche Zeichen wie Bindestriche und Doppelpunkte nicht.

## Notizen

Weitere Notizen hier.
