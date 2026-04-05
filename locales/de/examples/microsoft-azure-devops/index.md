# Microsoft Azure DevOps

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
  * [Microsoft DevOps CI: Ein unbefriedigendes Abenteuer](#microsoft-devops-ci-ein-unbefriedigendes-abenteuer)
  * [Hacker-News-Diskussionshighlights](#hacker-news-diskussionshighlights)
  * [Windows-Development-MVP](#windows-development-mvp)
  * [Zusammenfassung von Edward Thomson (Azure PM)](#zusammenfassung-von-edward-thomson-azure-pm)

## Zusammenfassung

### Thema

Wir wollen DevOps einsetzen, um unsere Projekte zu bauen, zu integrieren, auszurollen und zu hosten. Dabei betrachten wir Microsoft Azure DevOps.

  * Wir wollen eine schnelle und zuverlaessige Developer Experience, sowohl beim Einrichten der DevOps-Strecke als auch im laufenden Betrieb, zum Beispiel bei kurzen Build-Zeiten.

  * Wir wollen Microsoft Azure auch als Gesamtplattform mitbetrachten, etwa fuer Hosting von Anwendungen, Datenbanken und aehnlichem.

### Entscheidung

Wir entscheiden uns gegen Microsoft Azure DevOps.

### Status

Entschieden. Offen fuer eine Neubewertung, falls neue signifikante Informationen auftauchen.

## Details

### Annahmen

Es gelten die ueblichen DevOps-Annahmen, zum Beispiel wie im Buch *Accelerate* beschrieben.

  * Schnelle Builds helfen erheblich, weil sie Feedback-Schleifen beschleunigen.

  * Wir wollen einzelne Teile austauschen koennen, also bei Bedarf eigene schnelle Build-Server, ein eigenes Versionsverwaltungssystem oder einen selbst gehosteten CI-Server nutzen.

  * Gute und schlanke Benutzbarkeit ist wichtig, weil sie Developer Experience, Konsistenz, Klarheit, Sicherheit und Lernkurve beeinflusst.

  * Wenn etwas kaputt oder problematisch ist, wollen wir einen wirksamen Weg haben, es zu melden. Das gilt besonders fuer Sicherheitsprobleme.

### Randbedingungen

Keine bekannten. Azure kommuniziert den Anspruch, gut mit externen Werkzeugen zusammenzuspielen.

### Positionen

Wir haben Microsoft Azure DevOps gegenueber AWS als bestehendem Standard betrachtet.

Wir haben mit Azure DevOps, Azure Pipelines, Azure Repo und dem Aufsetzen neuer Server per Terraform experimentiert.

Wir haben versucht, Unterstuetzung durch Microsoft-Vertreter zu bekommen.

Wir haben Informationen aus Blogs und Hacker News gesammelt.

### Argumentation

Azure DevOps bewirbt ein starkes Gesamtangebot, aber aus unserer Sicht haelt es diesem Anspruch nicht stand, die Einzelteile arbeiten nicht gut zusammen, und der Support ist schwach.

Unsere Erfahrungen aus erster Hand:

  * Das Azure-Setup ist ein Durcheinander aus Benutzeroberflaechen, von denen einige mit Microsoft-Konten ueberlappen und andere nicht. Gleichzeitig sind Azure-Login, Microsoft.com-Login und Live.com-Login relevant.

  * Beim Setup sind wir auf ein kleineres Sicherheitsproblem gestossen und haben keine Loesung erhalten. Wir haben versucht, es ueber viele Kanaele und viele Microsoft-Ansprechpersonen zu melden, ohne Erfolg. Ueber Microsoft Security konnten wir es zwar melden, erhielten aber ein "won't fix".

  * Die Dokumentation ist haeufig falsch oder veraltet. Ein Teil des Problems scheint an Microsofts Suchmaschine zu liegen, ein anderer an schwacher SEO.

  * Terraform-Setup ist dokumentiert und funktioniert. Dennoch wirkt die Terraform-Unterstuetzung gegenueber AWS schwaecher, unter anderem weil Microsoft Business-Beziehungen mit Anbietern nutzt, um Kettenbeispiele fuer Terraform bereitzustellen.

Erfahrungen anderer:

  * Nachdem wir unsere eigene Einschätzung gemacht hatten, haben wir nach Erfahrungen anderer gesucht. Diese bestaetigten unsere Beobachtungen.

  * Andere berichteten ueber zusaetzliche Probleme mit Build-Zeiten und mit Bring-your-own-Build-Servern. Diese Probleme sind noch gravierender als UI-Probleme, weil Builds den Kern einer Build-Pipeline ausmachen und taeglich oft stattfinden.

  * Positiv fiel auf, dass Azure-Teammitglieder in den Diskussionsraeumen aktiv teilnahmen. Das rechnen wir Microsoft hoch an. Besonders beeindruckt hat uns Edward Thomson, Azure PM und Entwickler, durch direkte Kommunikation und technische Erklaerungen.

### Implikationen

Die Wahl von Microsoft Azure DevOps wirkt voraussichtlich etwa dreimal so teuer in Zeit und Kosten wie die Nichtwahl.

## Bezug

### Verwandte Entscheidungen

Wenn wir Azure DevOps waehlen, haengen viele weitere Angebote daran, darunter Azure Repo und Azure Pipeline. Wir vermuten, dass Azure DevOps entweder die Nutzung weiterer Azure-Faehigkeiten erleichtert oder den Einsatz anderer Anbieter erschwert.

Wir sehen, dass Microsoft grosse Fortschritte bei Developer Experience macht und aktiv Entwicklerwerkzeuge und Infrastruktur einkauft, zum Beispiel GitHub oder Citus.

Wenn wir Azure DevOps einsetzen wuerden, waere es naheliegend, diese uebernommenen Angebote ebenfalls staerker zu gewichten. Gleichzeitig muessten wir sie vorsichtig pruefen, weil Integrationsrisiken und personelle Wechsel nach Uebernahmen moeglich sind.

### Verwandte Anforderungen

Wir wollen sehr schnelle Build-Zeiten. Wir akzeptieren dafuer auch einen hohen Preisaufschlag, weil wir sehr schnell iterieren wollen.

Wir wollen sehr hohe Zuverlaessigkeit. Auch dafuer akzeptieren wir einen hohen Preisaufschlag, weil wir hochwertige Anwendungsfaelle testen, darunter Finanztransaktionen und vertrauliche Prozesse.

Zu unseren Top-4-DevOps-KPIs gehoert die mittlere Wiederherstellungszeit. Das setzt schnelle Builds und hohe Zuverlaessigkeit voraus.

### Verwandte Artefakte

Wir wollen, dass das Build-System Artefakte erzeugt, die in anderen Systemen weiterverwendet werden koennen, zum Beispiel in Artifactory.

### Verwandte Prinzipien

Leicht reversibel. Wir koennen Azure DevOps parallel zum bestehenden AWS-Setup evaluieren.

## Notizen

### Microsoft DevOps CI: Ein unbefriedigendes Abenteuer

<https://toxicbakery.github.io/vsts-devops/microsoft-devops-ci/>

Blogpost.

"As a software developer, I know first-hand how difficult it is to build quality products quickly and cheaply..." Der Artikel beschreibt Azure DevOps als Folge schlechter Entscheidungen und schwacher Ausfuehrung trotz guter Absichten.

### Hacker-News-Diskussionshighlights

<https://news.ycombinator.com/item?id=18983586>

Mehrere Stimmen berichten:

  * Azure DevOps schneide im Vergleich zu GitHub, GitLab, Jenkins, TeamCity und selbst gehosteten Loesungen am schlechtesten ab.

  * Die UI sei durchgehend schwerfaellig, Pull Requests besonders schwierig.

  * Die Oberflaeche aendere sich zwar, grundlegende Fehler blieben aber ueber lange Zeit bestehen.

  * Werkzeuge seien schlecht integriert, die UI langsam, und es fehle an guten Dashboards fuer Pull Requests, Builds und Releases.

  * Azure Boards wurde als besonders chaotisch beschrieben.

### Windows-Development-MVP

Ein Windows-Development-MVP schilderte, dass die UX-Probleme seit langer Zeit bekannt seien und intern mehrfach gemeldet wurden, ohne dass eine ausreichende Verbesserung folgte.

Genannte Beispiele:

* Pipelines mit Git-Repositories inklusive Submodulen lassen sich nicht sauber bauen.

* Das Bearbeiten des `PATH` fuer benutzerdefinierte Werkzeuge sei praktisch unmoeglich gewesen.

* Die neue Pipeline-Erfahrung fuehre neue Nutzende leicht in die falsche Dokumentation.

### Zusammenfassung von Edward Thomson (Azure PM)

Edward Thomson beschreibt sich als Program Manager fuer Azure DevOps und als Person, die an Code fuer Pull-Request-Merges arbeitet. Er bringt relevante Erfahrung aus GitHub, Microsoft und SourceGear mit.

Weitere Informationen:

* <https://www.edwardthomson.com/>
* <https://libgit2.github.io/>
* <https://www.allthingsgit.com/>
* <https://developertoolsweekly.com/>
