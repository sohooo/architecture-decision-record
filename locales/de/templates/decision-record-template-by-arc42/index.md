# Entscheidungsdokument-Vorlage nach arc42

<https://arc42.org/overview>

## 1. Einfuehrung und Ziele

Kurze Beschreibung der Anforderungen, treibenden Kraefte und ein Auszug oder Abstract der Anforderungen. Die drei wichtigsten, hoechstens fuenf Qualitaetsziele der Architektur mit der hoechsten Prioritaet fuer die wichtigsten Stakeholder. Ausserdem eine Tabelle zentraler Stakeholder mit ihren Erwartungen an die Architektur.

## 1.1 Ueberblick ueber die Anforderungen

### Inhalt

Kurze Beschreibung der funktionalen Anforderungen, treibenden Kraefte und ein Auszug oder Abstract der Anforderungen. Links zu vorhandenen Anforderungsdokumenten sowie Hinweise, wo sie zu finden sind.

### Motivation

Aus Sicht der Endnutzenden wird ein System erstellt oder geaendert, um eine fachliche Aktivitaet besser zu unterstuetzen und oder die Qualitaet zu verbessern.

### Form

Kurze textuelle Beschreibung, wahrscheinlich in tabellarischer Use-Case-Form. Falls Anforderungsdokumente existieren, sollte diese Uebersicht auf sie verweisen.

Halten Sie diese Auszuege so kurz wie moeglich. Waegen Sie die Lesbarkeit dieses Dokuments gegen moegliche Redundanz zu den Anforderungsdokumenten ab.

## 1.2 Qualitaetsziele

### Inhalt

Die drei wichtigsten, maximal fuenf Qualitaetsziele fuer die Architektur, deren Erfuellung fuer die wichtigsten Stakeholder am bedeutendsten ist. Gemeint sind ausdruecklich Qualitaetsziele fuer die Architektur. Verwechseln Sie diese nicht mit Projektzielen. Beides ist nicht notwendigerweise identisch. Die ISO-25010-Norm bietet einen guten Ueberblick ueber moegliche Themen.

### Motivation

Sie sollten die Qualitaetsziele Ihrer wichtigsten Stakeholder kennen, denn sie beeinflussen grundlegende Architekturentscheidungen. Formulieren Sie diese Qualitaeten moeglichst konkret und vermeiden Sie Buzzwords. Wenn Sie als Architektin oder Architekt nicht wissen, woran die Qualitaet Ihrer Arbeit gemessen wird ...

### Form

Eine Tabelle mit den wichtigsten Qualitaetszielen und konkreten Szenarien, nach Prioritaet sortiert.

## 1.3 Stakeholder

### Inhalt

Expliziter Ueberblick ueber die Stakeholder des Systems, also alle Personen, Rollen oder Organisationen, die

- die Architektur kennen sollten

- von der Architektur ueberzeugt werden muessen

- mit der Architektur oder dem Code arbeiten muessen

- die Architekturdokumentation fuer ihre Arbeit benoetigen

- Entscheidungen ueber das System oder seine Weiterentwicklung treffen muessen

### Motivation

Sie sollten alle Beteiligten kennen, die an der Entwicklung des Systems mitwirken oder von ihm betroffen sind. Andernfalls koennen spaeter unangenehme Ueberraschungen im Entwicklungsprozess auftreten. Diese Stakeholder bestimmen Umfang und Detaillierungsgrad Ihrer Arbeit und ihrer Ergebnisse.

### Form

Tabelle mit Rollennamen, Personennamen und ihren Erwartungen an die Architektur und ihre Dokumentation.

## 2. Randbedingungen

Alles, was Teams bei Design- und Implementierungsentscheidungen oder bei Entscheidungen ueber angrenzende Prozesse einschraenkt. Solche Randbedingungen koennen ueber einzelne Systeme hinausgehen und fuer ganze Organisationen oder Unternehmen gelten.

### Inhalt

Jede Anforderung, die Softwarearchitektinnen und Softwarearchitekten in ihrer Freiheit bei Design- und Implementierungsentscheidungen oder bei Entscheidungen ueber den Entwicklungsprozess einschraenkt. Diese Randbedingungen gehen teils ueber einzelne Systeme hinaus und gelten fuer ganze Organisationen oder Unternehmen.

### Motivation

Architektinnen und Architekten sollten genau wissen, wo sie bei Designentscheidungen frei sind und wo sie sich an Vorgaben halten muessen. Mit Randbedingungen muss immer umgegangen werden; sie koennen allerdings verhandelbar sein.

### Form

Einfache Tabellen mit Randbedingungen und Erlaeuterungen. Falls noetig, koennen diese in technische, organisatorische und politische Randbedingungen sowie Konventionen unterteilt werden, etwa Programmier-, Versions-, Dokumentations- oder Namenskonventionen.

## 3. Kontext und Scope

Grenzt Ihr System gegenueber seinen externen Kommunikationspartnern wie Nachbarsystemen und Nutzenden ab. Legt die externen Schnittstellen fest. Dargestellt aus fachlicher Perspektive, immer, oder optional aus technischer Perspektive.

### Inhalt

Systemgrenze und Kontext grenzen Ihr System, also seinen Scope, gegenueber allen Kommunikationspartnern ab, also Nachbarsystemen und Nutzenden, die den Kontext des Systems bilden. Dadurch werden die externen Schnittstellen festgelegt.

Falls noetig, unterscheiden Sie zwischen fachlichem Kontext, also domänenspezifischen Ein- und Ausgaben, und technischem Kontext, also Kanaelen, Protokollen oder Hardware.

### Motivation

Die fachlichen und technischen Schnittstellen zu Kommunikationspartnern gehoeren zu den kritischsten Aspekten Ihres Systems. Stellen Sie sicher, dass Sie diese vollstaendig verstehen.

### Form

- Verschiedene Kontextdiagramme

- Listen von Kommunikationspartnern und ihren Schnittstellen

## 3.1 Fachlicher Kontext

### Inhalt

Beschreibung aller Kommunikationspartner wie Nutzende oder IT-Systeme sowie Erklaerungen zu domänenspezifischen Eingaben, Ausgaben oder Schnittstellen. Optional koennen fachliche Formate oder Kommunikationsprotokolle ergaenzt werden.

### Motivation

Alle Stakeholder sollten verstehen, welche Daten mit der Umgebung des Systems ausgetauscht werden.

### Form

Jegliche Art von Diagrammen, die das System als Black Box zeigen und die fachlichen Schnittstellen zu den Kommunikationspartnern beschreiben.

Alternativ oder zusaetzlich koennen Sie eine Tabelle verwenden. Der Titel der Tabelle ist der Name Ihres Systems; die drei Spalten enthalten den Namen des Kommunikationspartners, die Eingaben und die Ausgaben.

## 3.2 Technischer Kontext

### Inhalt

Technische Schnittstellen, also Kanaele und Uebertragungsmedien, die Ihr System mit seiner Umgebung verbinden. Zusaetzlich eine Zuordnung fachlicher Ein- und Ausgaben zu diesen Kanaelen, also eine Erklaerung, welches I/O welchen Kanal nutzt.

### Motivation

Viele Stakeholder treffen Architekturentscheidungen auf Grundlage der technischen Schnittstellen zwischen System und Kontext. Vor allem Infrastruktur- oder Hardware-Designer entscheiden auf Basis dieser Schnittstellen.

### Form

Zum Beispiel ein UML-Deployment-Diagramm, das Kanaele zu Nachbarsystemen beschreibt, zusammen mit einer Zuordnungstabelle, die die Beziehungen zwischen Kanaelen und Ein- beziehungsweise Ausgaben zeigt.

## 4. Loesungsstrategie

Zusammenfassung der grundlegenden Entscheidungen und Loesungsstrategien, die die Architektur praegen. Sie kann Technologie, Top-Level-Zerlegung, Wege zur Erreichung zentraler Qualitaetsziele und relevante organisatorische Entscheidungen umfassen.

### Inhalt

Eine kurze Zusammenfassung und Erklaerung der grundlegenden Entscheidungen und Loesungsstrategien, die die Architektur des Systems formen. Dazu gehoeren

- Technologieentscheidungen

- Entscheidungen ueber die Zerlegung des Systems auf oberster Ebene, etwa die Nutzung eines Architektur- oder Entwurfsmusters

- Entscheidungen, wie zentrale Qualitaetsziele erreicht werden sollen

- relevante organisatorische Entscheidungen, etwa die Auswahl eines Entwicklungsprozesses oder die Auslagerung bestimmter Aufgaben an Dritte

### Motivation

Diese Entscheidungen bilden die Eckpfeiler Ihrer Architektur. Auf ihnen beruhen viele weitere Detailentscheidungen und Implementierungsregeln.

### Form

Halten Sie die Erklaerung dieser Schluesselentscheidungen kurz.

Begruenden Sie, was Sie entschieden haben und warum, ausgehend von Ihrer Problemstellung, den Qualitaetszielen und den zentralen Randbedingungen. Verweisen Sie auf Details in den folgenden Abschnitten, insbesondere Abschnitt 5 fuer Strukturdetails und Abschnitt 8 fuer Querschnittskonzepte.

Sie koennen eine Liste von Loesungsansaetzen oder eine Tabelle verwenden.

## 5. Bausteinsicht

Statische Zerlegung des Systems, Abstraktionen des Quellcodes, dargestellt als Hierarchie aus White Boxes, die Black Boxes enthalten, bis zum passenden Detailgrad.

### Inhalt

Die Bausteinsicht zeigt die statische Zerlegung des Systems in Bausteine wie Module, Komponenten, Subsysteme, Klassen, Schnittstellen, Pakete, Bibliotheken, Frameworks, Schichten, Partitionen, Ebenen, Funktionen, Makros, Operationen oder Datenstrukturen sowie deren Abhaengigkeiten wie Beziehungen und Assoziationen.

Diese Sicht ist fuer jede Architekturdokumentation verpflichtend. In der Analogie zu einem Haus ist dies der Grundriss.

### Motivation

Behalten Sie den Ueberblick ueber Ihren Quellcode, indem Sie seine Struktur durch Abstraktion verstaendlich machen.

So koennen Sie auf einem abstrakten Niveau mit Stakeholdern kommunizieren, ohne Implementierungsdetails offenzulegen.

### Form

Die Bausteinsicht ist eine hierarchische Sammlung von Black Boxes und White Boxes sowie deren Beschreibungen.

## 5.1 Whitebox Gesamtsystem

Hier beschreiben Sie die Zerlegung des Gesamtsystems mit der folgenden Whitebox-Vorlage. Sie enthaelt

- ein Ueberblicksdiagramm

- eine Begruendung fuer die Zerlegung

- Black-Box-Beschreibungen der enthaltenen Bausteine. Dafuer gibt es mehrere Alternativen:

  - eine Tabelle fuer einen kurzen und pragmatischen Ueberblick ueber alle enthaltenen Bausteine und ihre Schnittstellen

  - eine Liste von Black-Box-Beschreibungen der Bausteine gemaess der Black-Box-Vorlage, je nach Werkzeug etwa als Unterkapitel, Unterseiten oder geschachtelte Elemente

  - optional wichtige Schnittstellen, die in den Black-Box-Vorlagen eines Bausteins nicht erklaert sind, aber fuer das Verstaendnis der White Box wichtig sind

Da es so viele Moeglichkeiten gibt, Schnittstellen zu beschreiben, wird hier keine spezielle Vorlage dafuer vorgegeben.

Im besten Fall genuegen Beispiele oder einfache Signaturen.

## 5.2 Ebene 2

Hier koennen Sie die innere Struktur einzelner Bausteine aus Ebene 1 als White Boxes beschreiben.

Sie muessen entscheiden, welche Bausteine Ihres Systems wichtig genug sind, um eine derart detaillierte Beschreibung zu rechtfertigen. Bevorzugen Sie Relevanz vor Vollstaendigkeit. Beschreiben Sie wichtige, ueberraschende, risikoreiche, komplexe oder volatile Bausteine. Lassen Sie normale, einfache, langweilige oder standardisierte Teile des Systems weg.

### 5.2.1 White Box fuer Baustein 1

Beschreibt die innere Struktur von Baustein 1.

Verwenden Sie die Whitebox-Vorlage von oben.

## 6. Laufzeitsicht

Verhalten der Bausteine in Form von Szenarien, die wichtige Use Cases oder Features, Interaktionen an kritischen externen Schnittstellen, Betrieb und Administration sowie Fehler- und Ausnahmesituationen abdecken.

### Inhalt

Die Laufzeitsicht beschreibt das konkrete Verhalten und die Interaktionen der Systembausteine in Form von Szenarien aus diesen Bereichen:

- wichtige Use Cases oder Features: Wie fuehren Bausteine diese aus?

- Interaktionen an kritischen externen Schnittstellen: Wie arbeiten Bausteine mit Nutzenden und Nachbarsystemen zusammen?

- Betrieb und Administration: Starten, Hochfahren, Stoppen

- Fehler- und Ausnahmeszenarien

Hinweis: Das wichtigste Kriterium bei der Auswahl moeglicher Szenarien, Sequenzen oder Workflows ist ihre architektonische Relevanz. Es ist nicht wichtig, moeglichst viele Szenarien zu dokumentieren. Dokumentieren Sie lieber eine repraesentative Auswahl.

### Motivation

Sie sollten verstehen, wie Instanzen der Bausteine Ihres Systems ihre Aufgaben ausfuehren und zur Laufzeit kommunizieren. Solche Szenarien dienen vor allem dazu, die Architektur Stakeholdern zu vermitteln, die statische Modelle wie Bausteinsicht oder Verteilungssicht weniger gut lesen oder verstehen koennen.

### Form

Es gibt viele Notationen zur Beschreibung von Szenarien, zum Beispiel:

- nummerierte Schrittlisten in natuerlicher Sprache

- Aktivitaetsdiagramme oder Flussdiagramme

- Sequenzdiagramme

- BPMN oder EPCs

- Zustandsautomaten

- und weitere

## 6.n Laufzeitszenario n (1, 2, 3 usw.)

Fuegen Sie hier ein Laufzeitdiagramm oder eine textuelle Beschreibung des Szenarios ein.

Fuegen Sie eine Beschreibung der auffaelligen Aspekte der Interaktionen zwischen den in diesem Diagramm dargestellten Bausteininstanzen ein.

## 7. Verteilungssicht

Technische Infrastruktur mit Umgebungen, Rechnern, Prozessoren und Topologien. Zuordnung der Software-Bausteine zu Infrastrukturelementen.

### Inhalt

Die Verteilungssicht beschreibt:

- die technische Infrastruktur, mit der Ihr System ausgefuehrt wird, einschliesslich geografischer Standorte, Umgebungen, Rechner, Prozessoren, Kanaele, Netztopologien und weiterer Infrastrukturelemente

- die Zuordnung der Software-Bausteine zu diesen Infrastrukturelementen

Oft werden Systeme in verschiedenen Umgebungen betrieben, etwa Entwicklung, Test und Produktion. In solchen Faellen sollten alle relevanten Umgebungen dokumentiert werden.

Dokumentieren Sie die Verteilungssicht besonders dann, wenn Ihre Software als verteiltes System mit mehr als einem Rechner, Prozessor, Server oder Container ausgefuehrt wird oder wenn Sie eigene Hardware-Prozessoren oder Chips entwerfen und bauen.

Aus Softwaresicht genuegt es, die Infrastrukturelemente zu erfassen, die noetig sind, um die Verteilung Ihrer Bausteine zu zeigen. Hardware-Architektinnen und -Architekten koennen darueber hinaus in beliebiger Tiefe dokumentieren.

### Motivation

Software laeuft nicht ohne Hardware. Diese zugrunde liegende Infrastruktur beeinflusst Ihr System und moeglicherweise auch Querschnittskonzepte. Deshalb muessen Sie die Infrastruktur kennen.

### Form

Moeglicherweise ist das Deployment-Diagramm der obersten Ebene bereits in Abschnitt 3.2 als technischer Kontext enthalten, wobei die eigene Infrastruktur als eine Black Box dargestellt wird. In diesem Abschnitt zoomen Sie in diese Black Box hinein und verwenden weitere Deployment-Diagramme.

- UML bietet Deployment-Diagramme, um diese Sicht auszudruecken. Nutzen Sie sie, wahrscheinlich mit geschachtelten Diagrammen, wenn Ihre Infrastruktur komplexer ist.

- Wenn Ihre Hardware-Stakeholder andere Diagrammarten als UML bevorzugen, sollen sie jede Form verwenden duerfen, die Knoten und Kanaele der Infrastruktur angemessen darstellt.

## 7.1 Infrastruktur Ebene 1

Beschreiben Sie, meist in einer Kombination aus Diagrammen, Tabellen und Text:

- die Verteilung Ihres Systems auf mehrere Standorte, Umgebungen, Rechner, Prozessoren und aehnliches sowie die physischen Verbindungen dazwischen

- wichtige Begruendungen oder Motivation fuer diese Verteilungsstruktur

- Qualitaets- und oder Performance-Merkmale der Infrastruktur

- die Zuordnung von Softwareartefakten, also Bausteinen, zu Infrastrukturelementen

Fuer mehrere Umgebungen oder alternative Deployments kopieren Sie diesen arc42-Abschnitt fuer alle relevanten Umgebungen.

## 7.2 Infrastruktur Ebene 2

Hier koennen Sie die innere Struktur einzelner Infrastrukturelemente aus Infrastruktur-Ebene 1 beschreiben.

Bitte uebernehmen Sie dafuer die Struktur aus Ebene 1 fuer jedes ausgewaehlte Element.

## 8. Querschnittskonzepte

Uebergreifende, grundlegende Regeln und Loesungsansaetze, die fuer mehrere Teile des Systems relevant sind. Konzepte beziehen sich haeufig auf mehrere Bausteine. Dazu gehoeren zum Beispiel Domänenmodelle, Architekturmuster und -stile, Regeln fuer den Einsatz bestimmter Technologien oder Implementierungsregeln.

### Inhalt

Dieser Abschnitt beschreibt Querschnittskonzepte wie Praktiken, Muster, Regeln oder Loesungsideen. Solche Konzepte betreffen oft mehrere Bausteine und koennen viele verschiedene Themen umfassen.

### Motivation

Konzepte bilden die Grundlage fuer die konzeptionelle Integritaet der Architektur, also fuer Konsistenz und Homogenitaet. Damit leisten sie einen wichtigen Beitrag zu den inneren Qualitaeten Ihres Systems.

Dieser Abschnitt ist in der Vorlage genau fuer die zusammenhaengende Beschreibung solcher Konzepte vorgesehen.

Viele dieser Konzepte beziehen sich auf mehrere Bausteine oder beeinflussen sie.

### Form

Die Form kann variieren:

- Konzeptpapiere beliebiger Struktur

- Beispielimplementierungen, besonders fuer technische Konzepte

- uebergreifende Modellausschnitte oder Szenarien mit den Notationen der Architektursichten

### Struktur dieses Abschnitts

Waehlen Sie nur die fuer Ihr System wichtigsten Themen und vergeben Sie fuer jedes eine Ueberschrift auf Ebene 2, etwa 8.1 oder 8.2.

- Versuchen Sie NICHT, alle Themen des oben genannten Diagramms abzudecken.

### Hintergrund

Einige Themen innerhalb von Systemen betreffen haeufig mehrere Bausteine, Hardware-Elemente oder Entwicklungsprozesse. Es kann einfacher sein, solche Querschnittsthemen zentral zu kommunizieren oder zu dokumentieren, anstatt sie in den Beschreibungen aller betroffenen Elemente zu wiederholen.

Bestimmte Konzepte koennen alle Elemente eines Systems betreffen, andere nur wenige.

## 9. Architekturentscheidungen

Wichtige, teure, kritische, grossskalige oder risikoreiche Architekturentscheidungen inklusive ihrer Begruendungen.

### Inhalt

Wichtige, teure, grossskalige oder risikoreiche Architekturentscheidungen inklusive ihrer Begruendungen. Mit "Entscheidungen" ist hier die Auswahl einer Alternative anhand gegebener Kriterien gemeint.

Nutzen Sie Ihr Urteilsvermoegen, um zu entscheiden, ob eine Architekturentscheidung zentral in diesem Abschnitt dokumentiert werden sollte oder besser lokal, zum Beispiel innerhalb der Whitebox-Vorlage eines Bausteins. Vermeiden Sie redundante Texte. Verweisen Sie auf Abschnitt 4, in dem die wichtigsten Architekturentscheidungen bereits festgehalten wurden.

### Motivation

Stakeholder Ihres Systems sollten Ihre Entscheidungen nachvollziehen und rueckverfolgen koennen.

### Form

- ein ADR fuer jede wichtige Entscheidung

- eine nach Bedeutung und Konsequenzen sortierte Liste oder Tabelle

- oder eine ausfuehrlichere Darstellung in separaten Abschnitten je Entscheidung

### Hintergrund zu ADRs

Kleinere Dokumentationseinheiten lassen sich leichter lesen, erstellen und pflegen. Bei Architekturentscheidungen erleben Entwicklungsteams oft Folgendes:

- Die Entscheidung ist bekannt, weil sie zum Beispiel im Quellcode sichtbar ist,

- aber die Motivation hinter der Entscheidung fehlt.

Deshalb sollten Sie einige wichtige Entscheidungen zusammen mit ihrer Motivation und Begruendung dokumentieren.

### Unser Vorschlag zu Entscheidungen

Pflegen Sie eine Sammlung architektonisch signifikanter Entscheidungen, also solcher Entscheidungen, die Struktur, Qualitaetsmerkmale, wichtige insbesondere externe Abhaengigkeiten und Schnittstellen oder Konstruktionsmethoden beeinflussen.

## 10. Qualitaetsanforderungen

Qualitaetsanforderungen als Szenarien, gegebenenfalls mit Qualitaetsbaum fuer einen Ueberblick auf hoher Ebene. Die wichtigsten Qualitaetsziele sollten bereits in Abschnitt 1.2 beschrieben worden sein.

### Inhalt

Dieser Abschnitt enthaelt alle relevanten Qualitaetsanforderungen.

Die wichtigsten dieser Anforderungen wurden bereits in Abschnitt 1.2 beschrieben und sollten hier nur referenziert werden. In Abschnitt 10 sollten Sie zusaetzlich weniger wichtige Qualitaetsanforderungen erfassen, deren Nichterfuellung kein hohes Risiko erzeugt, die aber dennoch wuenschenswert sein koennen.

### Motivation

Da Qualitaetsanforderungen grossen Einfluss auf Architekturentscheidungen haben, sollten Sie wissen, welche Qualitaeten fuer Ihre Stakeholder wirklich wichtig sind, und diese spezifisch und messbar formulieren.

### Weitere Informationen

Siehe das umfangreiche Q42-Qualitaetsmodell unter <https://quality.arc42.org>.

## 10.1 Ueberblick ueber Qualitaetsanforderungen

### Inhalt

Ein Ueberblick oder eine Zusammenfassung der Qualitaetsanforderungen.

### Motivation

Oft begegnen uns Dutzende oder sogar Hunderte detaillierter Qualitaetsanforderungen. In diesem Ueberblicksabschnitt sollten Sie versuchen, diese zusammenzufassen, etwa durch Kategorien oder Themen, wie sie zum Beispiel ISO 25010:2023 oder Q42 vorschlagen.

Wenn diese zusammenfassenden Beschreibungen bereits praezise, spezifisch genug und messbar sind, koennen Sie Abschnitt 10.2 ueberspringen.

### Form

Verwenden Sie eine einfache Tabelle, in der jede Zeile eine Kategorie oder ein Thema und eine kurze Beschreibung der Qualitaetsanforderung enthaelt. Alternativ koennen Sie eine Mindmap verwenden, um diese Anforderungen zu strukturieren.

In der Literatur wird auch die Idee eines Qualitaetsattribut-Baums beschrieben, der den generischen Begriff "Qualitaet" als Wurzel nimmt und ihn baumartig verfeinert. [Bass+21] fuehrte dafuer den Begriff "Quality Attribute Utility Tree" ein.

## 10.2 Qualitaetsszenarien

### Inhalt

Qualitaetsszenarien machen Qualitaetsanforderungen konkret und erlauben zu entscheiden, ob sie erfuellt sind, also im Sinne von Akzeptanzkriterien. Stellen Sie sicher, dass Ihre Szenarien spezifisch und messbar sind.

Zwei Arten von Szenarien sind besonders hilfreich:

- Nutzungsszenarien, auch Anwendungsszenarien oder Use-Case-Szenarien genannt, beschreiben die Laufzeitreaktion des Systems auf einen bestimmten Reiz. Dazu gehoeren auch Szenarien, die Effizienz oder Performance des Systems beschreiben. Beispiel: Das System reagiert innerhalb von einer Sekunde auf eine Anfrage einer Nutzerin oder eines Nutzers.

- Aenderungsszenarien beschreiben den gewuenschten Effekt einer Modifikation oder Erweiterung des Systems oder seiner direkten Umgebung. Beispiel: Zusaetzliche Funktionalitaet wird implementiert oder Anforderungen an ein Qualitaetsmerkmal aendern sich, und Aufwand oder Dauer der Aenderung werden gemessen.

### Form

Typische Informationen fuer detaillierte Szenarien umfassen:

In Kurzform, wie im Q42-Modell bevorzugt:

- Kontext/Hintergrund: Um welche Art von System oder Komponente handelt es sich, und wie sieht die Umgebung oder Situation aus?

- Quelle/Reiz: Wer oder was initiiert oder verursacht ein Verhalten, eine Reaktion oder eine Aktion?

- Metrik/Akzeptanzkriterium: Eine Reaktion einschliesslich eines Messwerts oder einer Metrik

Die Langform von Szenarien, wie vom SEI und von [Bass+21] bevorzugt, ist detaillierter und umfasst:

- Szenario-ID: eine eindeutige Kennung des Szenarios

- Szenarioname: ein kurzer, beschreibender Name

- Quelle: die Entitaet, also Nutzerin, System oder Ereignis, die das Szenario ausloest

- Reiz: das ausloesende Ereignis oder die Bedingung, auf die das System reagieren muss

- Umgebung: der betriebliche Kontext oder Zustand, in dem das System den Reiz erlebt

- Artefakt: die Bausteine oder sonstigen Systemelemente, die vom Reiz betroffen sind

- Reaktion: das Ergebnis oder Verhalten, das das System als Antwort auf den Reiz zeigt

- Reaktionsmass: das Kriterium oder die Metrik, mit der die Systemreaktion bewertet wird

### Siehe auch

Seit Januar 2023 stellt arc42 ein pragmatisches Qualitaetsmodell bereit, das vorschlaegt, Qualitaetsanforderungen mit Hashtags oder Labels wie `#flexible`, `#efficient`, `#usable`, `#operable`, `#testable`, `#secure`, `#safe` und `#reliable` zu kennzeichnen.

## 11. Risiken und technische Schulden

Bekannte technische Risiken oder technische Schulden. Welche potenziellen Probleme existieren im oder um das System? Womit fuehlt sich das Entwicklungsteam unwohl?

### Inhalt

Eine nach Prioritaet geordnete Liste identifizierter technischer Risiken oder technischer Schulden.

### Motivation

"Risk management is project management for grown-ups" (Tim Lister, Atlantic Systems Guild.)

Das sollte Ihr Leitsatz fuer die systematische Erkennung und Bewertung von Risiken und technischen Schulden in der Architektur sein, die Management-Stakeholder wie Projektleitung oder Product Owner im Rahmen ihrer allgemeinen Risikoanalyse und Massnahmenplanung benoetigen.

### Form

Liste von Risiken und oder technischen Schulden, wahrscheinlich inklusive vorgeschlagener Massnahmen, um Risiken zu minimieren, abzumildern oder zu vermeiden beziehungsweise technische Schulden zu reduzieren.
