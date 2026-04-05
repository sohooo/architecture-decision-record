# Metriken, Monitore, Alerts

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
  * [Freiform-Textnachrichten vs. strukturierte Event-Nachrichten](#freiform-textnachrichten-vs-strukturierte-event-nachrichten)
  * [Graylog ist einfacher](#graylog-ist-einfacher)
  * [Prometheus braucht etwas Tuning](#prometheus-braucht-etwas-tuning)
  * [AWS-Dienste sind gemischt](#aws-dienste-sind-gemischt)
  * [Kafka](#kafka)
  * [Loki](#loki)
  * [Prometheus + alertmanager + Rollbar + Graylog + Grafana](#prometheus--alertmanager--rollbar--graylog--grafana)
  * [Thanos](#thanos)
  * [Prometheus HA](#prometheus-ha)
  * [Datadog + PagerDuty + Threat Stack](#datadog--pagerduty--threat-stack)
  * [Zabbix](#zabbix)
  * [Outlyer](#outlyer)
  * [Nagios + Nagiosgraph](#nagios--nagiosgraph)
  * [Prometheus + Grafana + AlertManager](#prometheus--grafana--alertmanager)
  * [DataDog + Sentry + PagerDuty](#datadog--sentry--pagerduty)
  * [Sensu + Graphite + ELK](#sensu--graphite--elk)
  * [Prometheus + Alertmanager](#prometheus--alertmanager)
  * [Sensu + Grafana + Graylog + Kibana + NewRelic](#sensu--grafana--graylog--kibana--newrelic)
  * [Prometheus + Circonus](#prometheus--circonus)
  * [icinga2 + VictorOps + NewRelic + Sentry + Slack](#icinga2--victorops--newrelic--sentry--slack)
  * [AppDynamics + Papertrail + PagerDuty + Healthchecks.io + Stackdriver](#appdynamics--papertrail--pagerduty--healthchecksio--stackdriver)
  * [icinga2 + elasticsearch](#icinga2--elasticsearch)
  * [DataDog + New Relic + ELK + EFK + Sentry + Alertmanager + VictorOps](#datadog--new-relic--elk--efk--sentry--alertmanager--victorops)
  * [Wavefront + Scalyr + PagerDuty + Stackstorm + Slack](#wavefront--scalyr--pagerduty--stackstorm--slack)
  * [Telegraf + Prometheus + InfluxDB + Grafana](#telegraf--prometheus--influxdb--grafana)
  * [Sematext + Logagent + Experience](#sematext--logagent--experience)
  * [Azure Monitor/Analytics + OpsGenie](#azure-monitoranalytics--opsgenie)
  * [Prometheus + Alertmanager + Grafana + Splunk + PagerDuty](#prometheus--alertmanager--grafana--splunk--pagerduty)
  * [Telegraf + Prometheus + Grafana + Alertmanager](#telegraf--prometheus--grafana--alertmanager)
  * [Prometheus + Grafana + Cloudwatch + Sentry + Kibana + Elasticsearch](#prometheus--grafana--cloudwatch--sentry--kibana--elasticsearch)
  * [PagerDuty + Monitis](#pagerduty--monitis)
  * [Prometheus + Grafana + Bosun](#prometheus--grafana--bosun)
  * [Azure Monitor/Analytics/Insights/Dashboards](#azure-monitoranalyticsinsightsdashboards)
  * [Grafana + Monitis + OpsGenie + Slack](#grafana--monitis--opsgenie--slack)
  * [Checkly + AppOptics + Cloudwatch + Heroku + PagerDuty + Papertrail](#checkly--appoptics--cloudwatch--heroku--pagerduty--papertrail)
  * [Instana + Logz.io + Slack](#instana--logzio--slack)
  * [SignalFX + Splunk + PagerDuty + Slack](#signalfx--splunk--pagerduty--slack)
  * [ELK + Prometheus + Grafana](#elk--prometheus--grafana)
  * [Datadog + Prometheus + Grafana](#datadog--prometheus--grafana)
  * [Nagios + ELK](#nagios--elk)
  * [Datadog vs. Site24x7 + StatusCake + PagerDuty + SumoLogic + Slack](#datadog-vs-site24x7--statuscake--pagerduty--sumologic--slack)
  * [Prometheus + AlertManager + Grafana + Stackdriver](#prometheus--alertmanager--grafana--stackdriver)
  * [Zabbix](#zabbix-1)

## Zusammenfassung

### Thema

Wir wollen Metriken, Monitore und Alerts einsetzen, weil wir wissen wollen, wie gut unsere Anwendungen funktionieren und wann es Probleme gibt.

### Entscheidung

In Arbeit.

### Status

Informationssammlung. Wir starten an den plausiblen Enden des Spektrums: mit dem am haeufigsten empfohlenen aelteren freien Werkzeug, Nagios, und dem am haeufigsten empfohlenen neueren kostenpflichtigen Werkzeug, New Relic.

## Details

### Annahmen

Wir wollen moderne, schnelle, zuverlaessige und responsive Webanwendungen bauen.

Wir wollen eher kaufen als selbst bauen.

### Randbedingungen

Wir wollen Werkzeuge, die gut mit unserer DevOps-Pipeline und unseren Deployment-Clouds zusammenarbeiten.

### Positionen

Wir recherchieren derzeit folgende Optionen:

  * AlertManager
  * AppDynamics
  * AppOptics
  * Azure Monitor/Analytics/Insights/Dashboards
  * Bosun
  * Checkly
  * Circonus
  * Cloudwatch
  * EFK
  * ELK
  * Grafana
  * Graphite
  * Graylog
  * Healthchecks.io
  * Heroku
  * icinga2
  * InfluxDB
  * Instana
  * Kafka
  * Logagent
  * Logz.io
  * Loki
  * Monitis
  * Nagios
  * Nagiosgraph
  * NewRelic
  * OpsGenie
  * Outlyer
  * PagerDuty
  * Papertrail
  * Prometheus
  * Rollbar
  * Scalyr
  * Sematext Metrics, Logs, Experience, Tracing
  * Sensu
  * SignalFX
  * Slack
  * Splunk
  * Stackdriver
  * Stackstorm
  * Telegraf
  * Thanos
  * VictorOps
  * Wavefront
  * Zabbix

### Argumentation

Bisher sehen wir Nagios und New Relic als zwei Enden des Spektrums. Nagios ist das aelteste, einfachste, freie und tragfaehige Werkzeug. New Relic ist das am staerksten ausgestattete, umfassendste, kostenpflichtige und tragfaehige Werkzeug. Mit diesen beiden starten wir die Bewertung. Bei Bedarf bewegen wir uns schrittweise durch das Spektrum.

Bisher hat Zabbix die besten Empfehlungen bekommen und scheint zugleich die umfassendsten Faehigkeiten zu bieten.

Bisher hat ELK die staerkste Open-Source-Popularitaet fuer "build over buy".

Bisher haben Prometheus plus Grafana die groesste Popularitaet insgesamt.

### Implikationen

TODO.

## Bezug

### Verwandte Entscheidungen

Die Wahl der Werkzeuge wird die Testbarkeit, Telemetrie und wahrscheinlich auch andere Systeme wie Customer Service oder Site Reliability Engineering beeinflussen.

### Verwandte Anforderungen

TODO.

### Verwandte Artefakte

TODO.

### Verwandte Prinzipien

Leicht reversibel.

Need for speed.

## Notizen

Ein ziemlich guter Open-Source-Stack ist:

* Prometheus fuer Metriken und metrikenbasierte Alerting-Regeln
* Grafana zur Darstellung der Metriken
* Elasticsearch/Logstash/Kibana (ELK) fuer Logs und strukturierte Events
* Pushover fuer Mobile-Benachrichtigungen

### Freiform-Textnachrichten vs. strukturierte Event-Nachrichten

Freiform-Textnachrichten sind zum Beispiel zufaellige Dinge, wie man sie in `/var/log/messages` findet, sowie bewusst von der Anwendung erzeugte Meldungen. Solche Nachrichten sind hilfreich, um andere Vorgaenge auf der Maschine zu erkennen, etwa Out-of-Memory-Situationen oder Hardwarefehler, enthalten aber auch viel Rauschen.

Strukturierte Event-Nachrichten werden von der Anwendung mit einem festen oder dynamischen Satz an Attributen erzeugt, zum Beispiel HTTP-Request-Logs, Buchungslogs oder User-Logins.

Im Allgemeinen ist es hilfreich, Details zu jeder Anfrage so zu loggen, dass man spaeter anhand von Attributen drill-down machen kann. Wenn also Dinge wie `userid` oder `sessionid` ueberall mitgeloggt werden, ist Nachverfolgung viel leichter. Explizites Tracing ist natuerlich ebenfalls gut. ELK dafuer zu nutzen ist so etwas wie eine einfache Variante von <https://www.honeycomb.io/>.

### Graylog ist einfacher

Graylog liess sich nach meiner Erfahrung einfacher aufsetzen.

### Prometheus braucht etwas Tuning

Mit Prometheus fuer Metriken bin ich im Allgemeinen zufrieden. Das Alerting braucht etwas Feinabstimmung, ist aber ziemlich gut. Vieles haengt von der Anwendung ab. Ich denke, es ist am besten, auf fuer Endnutzer sichtbare Bedingungen zu alerten und nicht direkt auf zugrunde liegende Ursachen. Seitenladezeit ist zum Beispiel gut, Requests pro Sekunde eher nicht. Allerdings weist null Requests pro Sekunde natuerlich auf ein Problem hin.

Der Vorteil eines Dienstes ist, dass er zusaetzliche Intelligenz out of the box liefert. Ich mag Datadog im Allgemeinen. Solche Dienste koennen allerdings erschreckend teuer werden, wenn viele Daten anfallen, und manche Preismodelle sind nicht besonders cloudfreundlich, zum Beispiel Abrechnung pro Instanz, obwohl Instanzen dynamisch sind. Zudem gibt es einen Unterschied zwischen Diensten, bei denen jede Anfrage direkt Umsatz bringt, und solchen, bei denen nur ein kleiner Teil der Anfragen Ertrag erzeugt. Man kann sehr viele Daten und gleichzeitig wenig Budget haben.

Ich arbeite an Diensten mit einer Milliarde Requests pro Tag. In diesem Bereich ergibt es Sinn, Monitoring und Logging selbst zu hosten. Wenn die Volumina kleiner sind, sind gehostete Dienste einfacher.

### AWS-Dienste sind gemischt

Meine Erfahrungen mit AWS-Diensten sind gemischt. Der Elasticsearch-Dienst war instabil, deshalb betreiben wir eigene Instanzen. CloudWatch-Metriken sind teuer, daher nutzen wir sie meist nur fuer Infrastruktur-Metriken statt fuer Anwendungen, also fuer gesundheitsbezogene Kennzahlen, bei denen AWS auf Instanzebene mehr wissen kann als Software in der Instanz. CloudWatch Logs aktualisieren sich langsam und haben wenig Metadaten. ELK hilft dabei. Wenn ich wirklich Echtzeitdaten will, ist Kafka als Transport fuer Logs besser. Das wird von Logstash recht gut unterstuetzt. Einen Kafka-Cluster zu betreiben ist allerdings nichts fuer schwache Nerven; es gibt viel freiliegende Infrastrukturarbeit.

### Kafka

Kommentar: Kafka kann manchmal extrem knifflig sein, oder aber so stabil laufen, dass man fast vergisst, dass es alles zusammenhaelt.

Kommentar: Kafka war stabil, aber es war ueberraschend viel Arbeit, es in Gang zu bringen. Ich denke dabei an eine relationale Datenbank, bei der man aber nur auf der "physischen" Ebene arbeitet, also mit Tablespaces, Dateien und Partitionen. Anfangs fehlten einige Verwaltungswerkzeuge, so dass wir eigene Programme schreiben mussten, um etwa eine Consumer Group zurueckzusetzen. <http://howfuckedismydatabase.com/nosql/>

Kommentar: Wir nutzen Kafka als "Puffer" fuer Lognachrichten und als Ort fuer Stream Processing in Echtzeit auf Daten aus mehreren Servern. Bei einem DDoS-Angriff muessen wir Daten ueber mehrere Instanzen hinweg analysieren koennen. Wenn wir direkt von den Servern nach ELK loggen, kann die Last den Elasticsearch-Cluster ueberfahren.

Kommentar: Kafka ist fuer uns gut, weil wir bei einem DDoS-Angriff Daten ueber mehrere Instanzen analysieren muessen. Direktes Logging nach ELK kann den Elasticsearch-Cluster ueberlasten.

Kommentar: Kafka erledigt weniger Arbeit und ist effizienter, daher kommt es mit der Last besser zurecht. Ausserdem queueen und retryen wir Kafka-Arbeit. Selbst wenn Kafka ueberlastet ist, stoert das Nutzende von Kibana nicht direkt, wie es der Fall waere, wenn Elasticsearch selbst kaempft.

Kommentar: Stream Processing bedeutet bei uns vor allem Missbrauch zu erkennen, etwa zu viel Traffic von einer einzelnen IP ueber den gesamten Cluster, und dann den Block clusterweit zu teilen.

Kommentar: Das `logstash-output-kafka`-Plugin ist im Moment leider recht unzuverlaessig. Ich bin ueber mehrere offene GitHub-Issues gestolpert, die nie behoben wurden. Ich moechte deshalb weg davon und stattdessen direkt aus den Anwendungen nach Kafka senden.

Kommentar: Wir senden strukturierte Events inzwischen direkt aus der Anwendung nach Kafka. Hauptgrund war, die Logdaten seltener anzufassen und Mehrfachlesen und -schreiben auf Platte zu vermeiden. In Systemen mit hohem Volumen kann Logging mehr Arbeit machen als die Anwendung selbst. Ich ueberlege, auch `journald` direkt senden zu lassen, ueber ein C-Programm.

### Loki

Loki sollte man genau beobachten. Es ist noch nicht ganz reif, aber wenn es soweit ist, duerfte es in diesem Stack gut passen. Loki ist ein Log-Aggregator von Grafana Labs und nutzt aehnliche Scraping- und Tag-Syntax wie Prometheus.

### Prometheus + alertmanager + Rollbar + Graylog + Grafana

Prometheus plus Alertmanager fuer Metriken. <3 Prometheus.

Rollbar beziehungsweise Graylog fuer Logging und Error Reporting. Es gibt hier Ueberschneidungen; ein kleiner Dienst braucht wahrscheinlich nicht beides.

Derzeit gehen Alerts einfach in einige Slack-Kanaele, bei denen interessierte Personen Benachrichtigungen aktiviert haben. Wenn wir On-Call ernster betreiben wuerden, ginge das eher in PagerDuty, VictorOps und aehnliche Werkzeuge.

Grafana fuer Graphen und Dashboards. Ich freue mich auch darauf zu sehen, ob die kommenden Logging-Funktionen Graylog ueberfluessig machen.

### Thanos

Wir nutzen Thanos als Frontend fuer unser HA-Setup. Es weiss, wie man HA-Paare dedupliziert.

Aktuell halten wir sechs Monate lokaler Prometheus-Daten vor. Das funktioniert fuer uns ordentlich. Gerade rollen wir Bucket Storage in unserem Thanos-Setup fuer langfristige Speicherung aus. Theoretisch wird GCS-Storage etwa 30 Prozent guenstiger sein als die GCE-Standard-Persistent-Disks, die wir aktuell verwenden.

Prometheus-Daten sichern wir derzeit nicht. Ueber das hinaus, was wir fuer Alerting benoetigen, sind uns die Daten nicht besonders wichtig. Unsere Flotte aendert sich von Jahr zu Jahr zu stark, als dass historische Daten aelter als ein paar Monate besonders spannend waeren. Vielleicht waere es interessant, einige Kernmetriken jahresuebergreifend zu halten. Ich koennte dafuer spezielle Recording Rules anlegen und sie via Federation speichern oder einfach Thanos ueberlassen.

Hinweis: Ich bin Prometheus-Entwickler.

### Prometheus HA

HA in Prometheus erreicht man ueber Duplizierung: Man betreibt mehrere Sammler und hat Verfahren, mehrfach zu pollen und spaeter zu deduplizieren.

Die Skalierung erfolgt ueber die Netzaufteilung, also unterschiedliche Prometheus-Instanzen pollen unterschiedliche Teile des Netzwerks.

Langzeitspeicherung ist nicht die Staerke von Prometheus und wird eher an Dinge wie Influx oder TimescaleDB ausgelagert. Letzteres deckt technisch auch HA-Aspekte mit ab. Ein Artikel dazu: <https://blog.timescale.com/prometheus-ha-postgresql-8de68d19b6f5?gi=7df160f10e07>

Die Long-Term-Themen habe ich selbst noch nicht ausprobiert, weil ich bisher nur experimentiere und Prometheus fuer kurzfristige Graphen nutze, waehrend LibreNMS mein Netzwerk langfristig ueberwacht.

### Datadog + PagerDuty + Threat Stack

Wir verwenden Datadog mit PagerDuty sowie Threat Stack und koennten kaum zufriedener sein. Mein einziger Kritikpunkt an DD sind die relativ hohen Kosten fuer die Speicherung von Metriken.

### Zabbix

Zabbix mit eigenen Skripten, um fast alles zu ueberwachen. Funktioniert hervorragend.

### Outlyer

Ich nutze Outlyer, muss aber dazusagen, dass ich dort arbeite und internes Dogfooding Pflicht ist.

Trotzdem brauche ich weiterhin Graylog, Sentry und StatusCake als Ergaenzung.

Das klingt voreingenommen, aber nachdem ich intern gluecklich mit Nagios und anderen Monitoringsystemen gearbeitet habe, wuerde ich in jedem neuen Job lieber eine gehostete Loesung kaufen und mir diesen Schmerz sparen.

### Nagios + Nagiosgraph

Wir betreiben Nagios fuer saemtliches Monitoring und Alerting. Alerts kommen per E-Mail fuer Warnungen und kritische Benachrichtigungen sowie ueber akustische App-Benachrichtigungen fuer kritische Alerts.

Nagiosgraph wird fuer Visualisierungen verwendet.

Dieses Setup hat sich als sehr effektiv erwiesen, um uns umfassend auf dem Laufenden zu halten, was in unserer Umgebung passiert. Wir betreiben und ueberwachen rund 110 missionskritische Server und etwa 760 Datenpunkte und nutzen dieses System seit ueber sieben Jahren.

Ich wuerde irgendwann gerne noch Logs mit Graylog oder ELK aggregieren.

### Prometheus + Grafana + AlertManager

Prometheus plus Grafana plus AlertManager ueber das starke Helm-Chart des Prometheus Operators. Logs gehen weiterhin in den Birch-Plan von LogDNA, weil wir festgestellt haben, dass ELK fuer unsere bescheidenen drei bis maximal fuenf Nodes auf GKE zu schwergewichtig ist.

### DataDog + Sentry + PagerDuty

Frueher habe ich meine Monitoring-Loesungen komplett selbst betrieben, mit Nagios, Icinga, Zabbix, ELK, Graylog2, Influx und vielen weiteren Werkzeugen. Die Wahrheit ist aber, dass der Aufwand fuer eigene Monitoring-Infrastruktur zu hoch ist, wenn man andere zu vergleichsweise geringen Kosten dafuer bezahlen kann.

Anderen den Betrieb der Monitoring-Infrastruktur zu ueberlassen, befreit meine Kundschaft davon, "das Monitoring des Monitorings" zu betreiben. Dadurch ist der Nutzen aus Plattformstabilitaet am Ende groesser als die Kosten von Monitoring as a Service.

### Sensu + Graphite + ELK

Meine Firma steht stark auf Self-Hosting.

Sensu -> PagerDuty

Graphite/Grafana

ELK (Elasticsearch, Logstash, Kibana)

### Prometheus + Alertmanager

Prometheus plus Alertmanager fuer Alerting. Mein Team glaubt, dass simples Monitoring gutes Monitoring ist.

Andere Systeme wie Logging und Tracing liefern reichhaltigen Kontext fuer die Diagnose, wenn jemand im On-Call einen Alert erhaelt. Wir bauen Alerts aber nie auf Logging oder Tracing selbst.

### Sensu + Grafana + Graylog + Kibana + NewRelic

Sensu, Grafana, Graylog, Kibana, New Relic.

### Prometheus + Circonus

Mit Prometheus instrumentierte Dienste -> Circonus fuer Analyse und Visualisierung.

### icinga2 + VictorOps + NewRelic + Sentry + Slack

Wir nutzen:

icinga2 fuer Monitoring und VictorOps fuer Alerting

NewRelic fuer detailliertes Service-Monitoring

Sentry fuer Error Tracking im Service

Slack und E-Mail als Teil des Alertings, ausgeloest durch NewRelic oder icinga2

### AppDynamics + Papertrail + PagerDuty + Healthchecks.io + Stackdriver

AppDynamics

Papertrail

PagerDuty

Healthchecks.io

Stackdriver

### icinga2 + elasticsearch

icinga2 mit Elasticsearch-Integration fuer Analysen und Graphite-plus-Grafana-Integration fuer Graphen.

Dank der Flexibilitaet von Apply Rules in icinga2 sehen Entwicklerinnen und Entwickler nur die Services, fuer die sie Benachrichtigungen erhalten.

Und ueber icinga2 director koennen Programmierende ihre eigenen Checks leicht definieren. Das geschieht alle paar Tage in grossem Stil und ohne nennenswerten Aufwand.

### DataDog + New Relic + ELK + EFK + Sentry + Alertmanager + VictorOps

Was wir aktuell haben:

DataDog fuer Metriken

New Relic fuer Application Monitoring

ELK fuer Logs

Sentry, selbst gehostet, fuer Exceptions

E-Mails, Slack und VictorOps fuer Alerts nach Schweregrad

Was wir kuenftig haben wollen:

Prometheus fuer Metriken, Grafana fuer Visualisierung

New Relic oder wahrscheinlich Elastic Search APM fuer Application Monitoring

EFK fuer Logging. Wahrscheinlich ist Loki von Grafana produktionsreif, wenn wir dort ankommen

Sentry fuer Exceptions

Alertmanager plus E-Mail plus VictorOps fuer Alerts

### Wavefront + Scalyr + PagerDuty + Stackstorm + Slack

Wavefront + Scalyr + PagerDuty + Stackstorm + Slack. Hinweis: arbeitet bei VMware.

### Telegraf + Prometheus + InfluxDB + Grafana

Telegraf fuer Servermetriken wie CPU, Platte, Speicher und Netzwerk. Wir nutzen Telegraf auch fuer SNMP-Monitoring unserer Netzwerkgeraete.

Prometheus fuer Anwendungsmetriken. Wir codieren Health Checks in unsere Anwendung, die dann von Prometheus gescraped werden.

InfluxDB fuer Time-Series-Storage. Dorthin gehen unsere Telegraf-Daten.

Grafana fuer Dashboards und Alerts. Die Alerting-Engine ist nicht besonders robust, erfuellt aber ihren Zweck. Alerts leiten wir auch nach Slack weiter.

Was mir im Moment fehlt, ist eine zentrale Logging-Loesung. ELK ist leistungsstark, aber schwer einzurichten und zu verwalten, und ich kenne keine freien Alternativen, die nah genug dran sind, um sie ernsthaft zu pruefen.

### Sematext + Logagent + Experience

Sematext fuer Metriken, Logs, Traces und bald auch fuer Real User Monitoring. Meiner Meinung nach einfacher und guenstiger, als N verschiedene Werkzeuge oder Dienste zu kombinieren.

Fuer Log Shipping haben wir frueher rsyslog benutzt und sind spaeter auf Logagent gewechselt.

Fuer Frontend-Crash-Reporting nutzen wir derzeit Sentry, wechseln aber voraussichtlich bald zu Experience.

Hinweis: Ich arbeite bei Sematext.

### Azure Monitor/Analytics + OpsGenie

Ich wuenschte, Log Analytics haette eine bessere Oberflaeche. Wir entfernen uns gerade von Splunk, das deutlich einfacher zu bedienen war.

### Prometheus + Alertmanager + Grafana + Splunk + PagerDuty

Prometheus, Alertmanager, Grafana, Splunk, PagerDuty.

Ein eigenes Benachrichtigungssystem sollte man wirklich nicht selbst betreiben. Splunk kann man durch ELK ersetzen, ausser das Security-Team bevorzugt Splunk.

### Telegraf + Prometheus + Grafana + Alertmanager

Telegraf als Collector, Prometheus plus Alertmanager fuer Monitoring und Alerting, integriert mit Slack-Kanaelen und PagerDuty fuer kritische Alerts. Grafana fuer Host-Metrik-Visualisierung.

### Prometheus + Grafana + Cloudwatch + Sentry + Kibana + Elasticsearch

Prometheus fuer Metriken und Alerts

Grafana fuer Prometheus-Dashboards

Cloudwatch zur Ueberwachung der Prometheus-Instanzen

Sentry fuer Exception Tracking

Kibana plus Elasticsearch

Graylog

Prometheus Push Gateway fuer Batch-Jobs und Cronjobs

SOP <https://github.com/rapidloop/sop> zum Weiterreichen von Metriken zwischen Prometheus-Instanzen

Clients verwenden entweder die Prometheus-Clients. Auf Client-Seite versuchen wir moeglichst `opencensus.io` zu verwenden.

### PagerDuty + Monitis

PagerDuty plus Monitis. Dazu einige eigene Azure Functions fuer Health Checks bestimmter Dienste.

Wir wollen dieses Jahr noch Prometheus und Grafana einfuehren.

### Prometheus + Grafana + Bosun

Prometheus fuer die Speicherung der Zeitreihendaten. Grafana fuer Visualisierung. Bosun fuer Alert-Management.

### Azure Monitor/Analytics/Insights/Dashboards

Reiner Azure-Stack: Azure Monitor, Log Analytics, App Insights, Azure Dashboards plus Pager Duty.

### Grafana + Monitis + OpsGenie + Slack

Grafana fuer Monitoring von Container-Services in Kubernetes via Prometheus.

Monitis fuer End-to-End-Service-Monitoring, vor allem fuer Web-APIs und Webanwendungen.

OpsGenie fuer Alert-Management.

Slack fuer Statusinformationen aus unseren Systemen.

### Checkly + AppOptics + Cloudwatch + Heroku + PagerDuty + Papertrail

Langjaehriger DevOps-Engineer hier. Ich wuerde mich ueber Meinungen zu meinem bootstrapped SaaS <https://checklyhq.com> freuen. Wir machen API-Monitoring und Transaction Monitoring fuer Websites mit ziemlich tiefem Alerting.

Ich habe Checkly gestartet, weil aktives beziehungsweise synthetisches Monitoring im API-Bereich begrenzt und teuer war. Browser-basiertes beziehungsweise skriptgesteuertes Monitoring ist noch proprietaerer und noch teurer. Wir nutzen Puppeteer und halten das Pricing so niedrig wie moeglich.

Unser Monitoring-Stack:

Checkly

AppOptics fuer eigenes Graphing

AWS Cloudwatch und SNS fuer SMS-Nachrichten

eingebaute Heroku-Alerts

PagerDuty

Papertrail

### Instana + Logz.io + Slack

Instana alarmiert uns in Slack bei Infrastrukturproblemen oder Performance-Verschlechterungen, und wir haben `logz.io` so konfiguriert, dass bei einem bestimmten Volumen an Fehlerlogs aus der Anwendungsebene ebenfalls Slack-Alerts ausgeloest werden.

### SignalFX + Splunk + PagerDuty + Slack

Aktuell nutzen wir SignalFX, Splunk, PagerDuty und Slack. Ich bin kein grosser Fan von SignalFX, auch wenn das Support-Team sehr freundlich und reaktionsschnell ist. Splunk finde ich gut, wenn man es bezahlen kann, ebenso PagerDuty und Slack.

Frueher habe ich den TICK-Stack verwendet, wobei das meiste "C" in Wahrheit eher ein "G" war, also Grafana, obwohl ich Chronograf etwas genutzt habe. Das war grossartig, aber im Betrieb aufwendig. Klassisches SaaS-versus-Self-Hosting-Dilemma.

Ich habe auch DataDog, New Relic, Graylog, ELK und BugSnag verwendet. DataDog und New Relic gefallen mir sehr, Graylog ist ziemlich gut. Von ELK bin ich dagegen kein grosser Fan. BugSnag ist ebenfalls ordentlich; Error- und Exception-Tracking kann in vielen Faellen sogar ein brauchbarer Ersatz fuer vollstaendiges Log-Monitoring sein.

### ELK + Prometheus + Grafana

Wie viele andere nutzen wir ELK fuer Logs und Prometheus plus Grafana fuer alles andere.

Dieses Setup laesst sich leicht betreiben, wenn man sich erlaubt, gelegentlich Daten zu verlieren. Wenn zum Beispiel unsere Elasticsearch-Datenbank in einen schlechten Zustand geraet, was bei uns leider alle zwei bis drei Monate vorkommt, verzichten wir auf HA, verwerfen die Daten und machen weiter. Wenn man zwingend HA oder Langzeitaufbewahrung braucht, wird es schwierig.

### Datadog + Prometheus + Grafana

Ich habe Datadog zunaechst monatlich eingerichtet, weil es bei meinem Einstieg gar kein Monitoring und kein Alerting gab. Nur einige wenige Sites wurden alle fuenf Minuten auf Uptime geprueft. Datadog war mit Abstand am einfachsten aufzusetzen. Wenn ich die anderen Probleme abgearbeitet habe, wechsle ich wahrscheinlich zu Prometheus plus Grafana. Beim Log-Management bin ich noch nicht entschieden.

### Nagios + ELK

Wir unterstuetzen mehr als 100 Produkte.

On-Prem ist es meist Nagios plus ELK. In der Cloud migrieren wir gerade von DataDog zu NewRelic.

### Datadog vs. Site24x7 + StatusCake + PagerDuty + SumoLogic + Slack

Wir haben frueher Datadog genutzt, fanden es fuer unsere Anforderungen aber viel zu teuer. Es ist grossartig, aber eben auch sehr kostspielig. Wir konnten `site24x7.com` mit einem Jahresabo fuer etwa zwei bis drei Monate der Kosten von Datadog aufsetzen.

Unser Monitoring-Stack:

Site24x7 fuer APM, externes URL-Monitoring, SMTP-Mailflow-Monitoring, SSL-Ablaufdaten und Prozessmonitoring.

StatusCake fuer URL-Monitoring und Bestaetigung. Es ist unser Backup fuer den Fall, dass Site24x7 etwas verpasst, was zwar nicht passiert, aber StatusCake ist fuer externe Ports und Dienstmonitoring flexibler.

Beide Werkzeuge eskalieren nach PagerDuty, und die Eskalationen landen anschliessend in Slack.

SumoLogic fuer Log-Monitoring. Ein starkes Werkzeug, aber fuer unsere Bedarfe etwas kompliziert.

Von Slack aus koennen wir Alerts bestaetigen oder Gegenmassnahmen ausloesen.

Ausserdem haben wir viele Site24x7-Automationen, die mit commando.io fuer "BedOps" gekoppelt sind. Wenn ein Alert ausgeloest wird, starten wir einige Skripte oder Automationen, um das Problem direkt zu beheben. In 99 Prozent der Faelle halten uns Automationen plus Skripte aus groesseren Schwierigkeiten heraus.

Wir haben interne Runbooks in unserer Wissensdatenbank fuer die Faelle, in denen die Automationen scheitern oder Dinge ausserhalb ihres Geltungsbereichs behoben werden muessen.

### Prometheus + AlertManager + Grafana + Stackdriver

Prometheus in Operator-Form, AlertManager und Grafana fuer Metriken in unseren GKE-Clustern und VMs.

Google Stackdriver fuer Logs, weil es standardmaessig aktiv ist und aktuell fuer unsere Anforderungen ausreicht.

### Zabbix

Zabbix fuer alles. Keine zusaetzliche Software noetig.
