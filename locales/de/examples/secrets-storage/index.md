# Secrets Storage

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
  * [Vault by HashiCorp](#vault-by-hashicorp)
  * [LastPass](#lastpass)
  * [Bitwarden](#bitwarden)
  * [EnvKey](#envkey)
  * [Confidant by Lyft](#confidant-by-lyft)
  * [Devolutions Password Server](#devolutions-password-server)
  * [Secret Server by Thycotic](#secret-server-by-thycotic)

## Zusammenfassung

### Thema

Wir muessen Secrets speichern, zum Beispiel Passwoerter, private Schluessel, Authentifizierungs-Token und aehnliches.

Ein Teil der Secrets ist benutzerorientiert. Eine Entwicklerin oder ein Entwickler soll zum Beispiel auf dem Mobiltelefon ein Passwort fuer einen Dienst nachschlagen koennen.

Ein anderer Teil der Secrets ist systemorientiert. Unsere Continuous-Delivery-Pipeline muss zum Beispiel Zugangsdaten fuer unser Cloud-Hosting abrufen koennen.

### Entscheidung

Bitwarden fuer benutzerorientierte Secrets.

Vault by HashiCorp fuer systemorientierte Secrets.

### Status

Entschieden. Offen fuer neue Alternativen, falls sich bessere Optionen ergeben.

## Details

### Annahmen

Fuer diesen Zweck und unseren aktuellen Reifegrad schaetzen wir benutzerorientierten Komfort, zum Beispiel gut nutzbare Mobile Apps.

  * Wir wollen unterwegs schnell und einfach auf Secrets zugreifen koennen, etwa fuer On-Call-Arbeit im Site Reliability Engineering.

  * Wir wollen einige Secrets gezielt mit bestimmten Personen oder Teams teilen koennen.

Wir versuchen hier nicht, alles an einen einzigen Anbieter zu binden, also nicht ausschliesslich Amazon, Azure oder Google zu nutzen.

Wir wollen keine ad-hoc Ansaetze wie "merk es dir", "schreib es auf einen Zettel" oder "jede Person organisiert ihre Speicherung selbst".

Unser Sicherheitsmodell ist fuer diesen Zweck kompatibel mit angesehenen Standardprodukten, zum Beispiel SaaS-Werkzeugen fuer Passwortverwaltung.

### Randbedingungen

Aktuell wollen wir etwas Einfaches: kein eigener Code, keine Serverinstallation, kein grosser Einfuehrungsaufwand und kein Zwang, sofort alles fuer alle zu standardisieren.

### Positionen

Wir haben betrachtet:

1. Benutzerorientierte Passwortmanager von der Stange: LastPass, 1Password, Bitwarden, Dashlane, KeePass, `pass`, GPG und weitere.

2. Systemorientierte Standardprodukte fuer Secret-Management: AWS KMS, Vault by HashiCorp, EnvKey, Secret Server by Thycotic, Devolutions Password Server, Confidant by Lyft.

3. Austauschorientierte Ansaetze wie ein gemeinsames Google-Dokument, ein geteilter Slack-Kanal oder ein gemeinsamer Netzwerkordner.

4. Low-Tech-Ad-hoc-Methoden wie sich Passwoerter merken, aufschreiben oder jeder Person ihre eigene Methode ueberlassen.

### Argumentation

Bitwarden, LastPass, 1Password und Dashlane sind allesamt kommerzielle Standardprodukte.

  * Sie bieten aehnliche Arten von Funktionen fuer Einzelpersonen, Teams und Organisationen.

  * Sie bieten Desktop-Clients fuer Windows und macOS sowie mobile Apps fuer Android und iOS.

  * Sie bieten Browser-Erweiterungen fuer Chrome und Firefox, etwa zum automatischen Ausfuellen von Formularen.

Bitwarden hat fuer uns zwei Vorteile gegenueber den anderen:

  * Bitwarden ist Open Source. Dadurch kann die Sicherheit peer-reviewt werden, und das Produkt geniesst in sicherheitsorientierten Entwicklerkreisen breites Vertrauen.

  * Berichte aus der Praxis zeigen eine deutliche Vorliebe vieler Software-Teams fuer Bitwarden gegenueber den Alternativen.

Ein typischer positiver Erfahrungsbericht: <https://jcs.org/2017/11/17/bitwarden>

Eine typische Vergleichsseite mit Community-Votings: <https://stackshare.io/stackups/bitwarden-vs-dashlane>

KeePass, `pass`, GPG und aehnliche Werkzeuge stellen wir zurueck, weil sie zusaetzliche Komplexitaet mitbringen. Fuer technisch sehr versierte Nutzende sehen sie weiterhin nach guten Loesungen aus. Gerade GPG wirkt stark fuer Personen, die systemuebergreifende CLI-orientierte Workflows wollen.

KMS stellen wir zurueck, weil es zu stark an einen einzelnen Cloud-Anbieter bindet.

Fuer systemorientierte Anforderungen waehlen wir Vault, weil die Rueckmeldungen aussergewoehnlich positiv sind und HashiCorp einen sehr guten Ruf fuer qualitativ hochwertige Software und guten Support hat.

Die Austausch-Ansaetze ueber geteilte Dokumente, Kanaele oder Netzwerkordner lehnen wir ab. Sie bieten nicht die Sicherheitsqualitaeten, die wir wollen.

Die ad-hoc Low-Tech-Methoden lehnen wir ebenfalls ab, weil sich alle einig sind, dass das keine tragfaehige langfristige Loesung ist.

### Implikationen

Entwicklerinnen und Entwickler muessen Secrets moeglicherweise an zwei Stellen verfolgen: Bitwarden fuer benutzerorientierten Zugriff und Vault fuer systemorientierten Zugriff.

## Bezug

### Verwandte Entscheidungen

Die Wahl des CI/CD-Servers muss nachweisen, dass er auf Secrets zugreifen kann.

Wir muessen noch entscheiden, wie Secrets organisatorisch verwaltet werden, etwa in Bezug auf Richtlinien, Rotation und Zuständigkeiten.

### Verwandte Anforderungen

Secrets bringen verbundene Anforderungen an Compliance, Auditing sowie Onboarding und Offboarding aus dem HR-Kontext mit sich.

### Verwandte Artefakte

Wir erwarten, dass einige Secrets in Umgebungsvariablen exportiert werden.

### Verwandte Prinzipien

Leicht reversibel.

Leicht parallel einsetzbar, also mehrere Passwortmanager nebeneinander moeglich.

Guenstig auszuprobieren, also kostenlose Testphase und wenig Bindung.

## Notizen

Bewertungsnotizen hier. Die folgenden Notizen stammen aus oeffentlichen Kommentaren auf verschiedenen DevOps-Diskussionsplattformen.

### Vault by HashiCorp

Vault ist hier ziemlich genau das, was man will.

Man sollte Vault aber nicht einfach direkt in Produktion werfen, sondern zuerst in einer Testumgebung aufsetzen, weil die Dokumentation von HashiCorp trotz grossartiger Produkte ziemlich lueckenhaft sein kann.

Die Lernkurve ist steil und das Aufsetzen nicht trivial.

Die Erstkonfiguration ist etwas schmerzhaft. Es lohnt sich trotzdem, und die Community hilft genug weiter, um voranzukommen.

Die Dokumentation ist rau, aber online gibt es viele Guides von Leuten, die Vault eingerichtet haben. Wenn man mehrere davon kombiniert, kommt man zu einem funktionierenden Setup.

Die Erstinstallation erforderte Anpassungen an den Helm-Charts fuer Vault und Consul. Technisch lassen sich viele andere Backends nutzen, aber das wird hier ausdruecklich nicht empfohlen. Das Backend beziehungsweise Consul kann sehr klein bleiben, wenn nicht sehr viele Daten gespeichert werden.

Es ist sinnvoll, sich frueh mit der CLI vertraut zu machen, weil die GUI eher wie ein Proof of Concept oder ein Werbeportal fuer die Enterprise-Edition wirkt.

Unangenehm ist, dass man es nicht einfach "vorbefuellen" kann. Wenn ein Eintrag zum Beispiel fuenf Felder hat, muss jedes Feld einzeln gepflegt werden. Es gibt also keine sauber vordefinierten Feldsets pro Kategorie.

Zusaetzlich lohnt sich ein Blick auf Goldfish als UI fuer Vault. Das kann helfen, Teams mit an Bord zu holen. Ein typischer Setup-Pfad ist:

1. Consul aufsetzen.
2. Vault auf Consul konfigurieren.
3. Goldfish auf Vault konfigurieren.
4. Einen Cronjob fuer Consul-Snapshots als Backup einrichten.

### LastPass

LastPass Teams wurde genutzt und bietet benutzerdefinierte Templates, ACLs und insgesamt wenig Fehlendes.

Eine Einfuehrung in einer Organisation wurde mit C+ oder B- bewertet. Das groesste Problem war mangelnde Zuverlaessigkeit. Innerhalb von 90 Tagen kam es mehrfach zu Stunden, in denen Tresore in den Offline-Modus gingen. Das ist problematisch, wenn ueber 4.000 Passwoerter in mehr als 20 gemeinsam genutzten Ordnern liegen.

Es gab ungekennzeichnete Ausfaelle mit verschlechtertem Dienst: Login funktioniert, aber Sites werden nicht geladen, Zufallsfunktionen in der Admin-Oberflaeche sind kaputt oder Schluessel fuer neue Top-Level-Ordner werden nicht korrekt geteilt.

Fuer Integrationen kann das Produkt leicht nutzbar sein, wenn die ACLs sauber nach Least Privilege aufgebaut sind. Wenn die ACL-Struktur jedoch schlecht ist, wird es schnell aufwendig.

Mit bereits sauber aufgebauten ACL- oder Gruppenstrukturen soll das AD/LDAP-Sync-Tool fuer Windows gut funktionieren.

### Bitwarden

Bitwarden bringt ein gutes Tooling mit: WebUI, CLI, Mobile und Desktop. Es kann selbst gehostet werden, ist relativ einfach einzurichten, hat brauchbare Dokumentation und wird von PrivacyTools empfohlen.

### EnvKey

<https://www.envkey.com/> ist ein SaaS-Angebot. Es ist sehr einfach zu implementieren, zu integrieren und zu verwalten.

Features:

  * Schutz von API-Schluesseln und Zugangsdaten

  * Konfiguration ueberall synchron halten

  * Ende-zu-Ende-verschluesseltes Konfigurations- und Secret-Management

  * Unsichere Weitergabe und Konfigurationswildwuchs verhindern

  * Integration in wenigen Minuten

Faehigkeiten:

  * Konfiguration und Zugriffslevel fuer alle Apps, Umgebungen und Teams an einer Stelle verwalten

  * Jede Entwicklungs- oder Serverumgebung mit genau einer Umgebungsvariablen konfigurieren

Vorteile:

  * Gute Startseite

  * Klares Value Proposition

  * Sehr gute Web-App

  * Gute Beispieldaten, etwa fuer Algolia, AWS, Datadog, GitHub und Stripe

  * Ein 30-minuetiges Gespraech mit dem Gruender wirkte fachlich fundiert, ehrlich bezueglich Vor- und Nachteilen und partnerschaftlich denkbar

  * Das Unternehmen ist im Kern eine typische Y Combinator Gruendung mit einem Gruender; 120.000 US-Dollar Finanzierung im Januar 2018

  * Fokus auf Enterprise-Funktionen, insbesondere der Weg von EnvKey-Cloud-Hosting hin zu On-Prem oder BYOC

  * Moeglicher Pfad: zuerst EnvKey fuer einfache Nutzung, spaeter oder parallel Vault

### Confidant by Lyft

<https://lyft.github.io/confidant/>

Confidant ist ein Open-Source-Dienst fuer Secret-Management mit benutzerfreundlicher Speicherung und sicherem Zugriff auf Secrets, entwickelt bei Lyft.

KMS-Authentifizierung: Confidant loest das Henne-Ei-Problem der Authentifizierung mit AWS KMS und IAM. IAM-Rollen koennen sichere Tokens generieren, die von Confidant geprueft werden. Zusaetzlich verwaltet Confidant KMS-Grants fuer IAM-Rollen.

Verschluesselung versionierter Secrets im Ruhezustand: Confidant speichert Secrets append-only in DynamoDB und erzeugt fuer jede Revision jedes Secrets einen eigenen KMS-Datenschluessel.

Benutzerfreundliche Web-Oberflaeche: Confidant bietet eine AngularJS-Weboberflaeche, mit der Endanwenderinnen und Endanwender Secrets, Zuordnungen zu Services und Aenderungshistorien einfach verwalten koennen.

### Devolutions Password Server

<https://server.devolutions.net/>

Sicherer Zugriff auf privilegierte Konten und Sitzungen, Verwaltung und Ueberwachung in einem Produkt.

### Secret Server by Thycotic

Weitere Bewertungspunkte koennen hier ergaenzt werden.
