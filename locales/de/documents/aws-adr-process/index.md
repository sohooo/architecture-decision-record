# AWS-Prozess fuer Architectural Decision Records

<https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html>

Ein Architecture Decision Record (ADR) ist ein Dokument, das eine Entscheidung des Teams zu einem wesentlichen Aspekt der geplanten Softwarearchitektur beschreibt. Jedes ADR beschreibt die Architekturentscheidung, ihren Kontext und ihre Konsequenzen. ADRs haben Zustaende und folgen deshalb einem Lebenszyklus. Ein Beispiel fuer ein ADR findet sich im Anhang der AWS-Dokumentation.

Der ADR-Prozess erzeugt eine Sammlung von Architecture Decision Records. Diese Sammlung bildet das Decision Log. Das Decision Log liefert Projektkontext sowie detaillierte Informationen zu Implementierung und Design. Projektmitglieder ueberfliegen die Ueberschriften einzelner ADRs, um einen Ueberblick ueber den Projektkontext zu erhalten. Fuer Details zu Implementierung und Entwurfsentscheidungen lesen sie die ADRs vollstaendig.

Wenn ein Team ein ADR akzeptiert, wird es unveraenderlich. Wenn neue Erkenntnisse eine andere Entscheidung erfordern, schlaegt das Team ein neues ADR vor. Wird dieses neue ADR akzeptiert, ersetzt es das vorherige.

## Umfang des ADR-Prozesses

Projektmitglieder sollten fuer jede architektonisch wesentliche Entscheidung, die das Softwareprojekt oder Produkt beeinflusst, ein ADR erstellen, insbesondere fuer:

* Struktur, zum Beispiel Muster wie Microservices

* Nichtfunktionale Anforderungen wie Sicherheit, Hochverfuegbarkeit und Fehlertoleranz

* Abhaengigkeiten wie die Kopplung von Komponenten

* Schnittstellen wie APIs und publizierte Vertraege

* Umsetzungstechniken wie Bibliotheken, Frameworks, Werkzeuge und Prozesse

* Funktionale und nichtfunktionale Anforderungen sind die haeufigsten Ausloeser fuer den ADR-Prozess.

## Inhalt eines ADR

Wenn das Team erkennt, dass ein ADR noetig ist, beginnt ein Teammitglied mit dem Schreiben anhand einer projektweiten Vorlage. Die Vorlage vereinfacht die Erstellung und stellt sicher, dass alle relevanten Informationen erfasst werden. Mindestens sollte jedes ADR den Kontext der Entscheidung, die Entscheidung selbst und die Folgen fuer Projekt und Liefergegenstaende definieren. Eine der staerksten Eigenschaften der ADR-Struktur ist, dass sie den Grund fuer eine Entscheidung in den Mittelpunkt stellt und nicht nur ihre Implementierung. Wer versteht, warum das Team eine Entscheidung getroffen hat, kann sie leichter uebernehmen. Zugleich wird verhindert, dass andere Architektinnen oder Architekten, die am Entscheidungsprozess nicht beteiligt waren, spaeter ohne Kontext dagegen entscheiden.

## Einfuehrungsprozess fuer ADRs

Jedes Teammitglied kann ein ADR erstellen. Das Team sollte aber definieren, wer Eigentuemerschaft fuer ein ADR traegt. Jede Autorin oder jeder Autor, die oder der als Owner eines ADR gilt, sollte dessen Inhalt aktiv pflegen und kommunizieren. Andere Teammitglieder koennen jederzeit beitragen. Wenn sich der Inhalt aendert, bevor das Team das ADR akzeptiert, sollte der Owner diese Aenderungen freigeben.

Nachdem das Team eine Architekturentscheidung und ihren Owner identifiziert hat, stellt der Owner das ADR zunaechst in den Zustand **Proposed**. ADRs im Zustand Proposed sind bereit fuer die Review.

Danach startet der Owner den Review-Prozess. Ziel ist zu entscheiden, ob das Team das ADR akzeptiert, Nacharbeit benoetigt oder es ablehnt. Das Projektteam, einschliesslich des Owners, prueft das ADR. Das Review-Meeting sollte mit einem dedizierten Zeitfenster zum Lesen des ADR beginnen. Im Durchschnitt genuegen dafuer 10 bis 15 Minuten. In dieser Zeit liest jedes Teammitglied das Dokument und markiert unklare Punkte mit Kommentaren und Fragen. Nach dieser Phase geht der Owner alle Kommentare mit dem Team durch.

Wenn das Team Verbesserungsbedarf feststellt, bleibt das ADR im Zustand **Proposed**. Der Owner formuliert die Massnahmen und weist ihnen gemeinsam mit dem Team Verantwortliche zu. Alle Teammitglieder koennen an diesen Punkten mitarbeiten. Es liegt in der Verantwortung des Owners, den Review-Prozess neu anzusetzen.

Das Team kann auch entscheiden, ein ADR abzulehnen. In diesem Fall fuegt der Owner eine Begruendung fuer die Ablehnung hinzu, damit spaetere Diskussionen zum selben Thema vermieden werden. Danach wird der Zustand auf **Rejected** gesetzt.

Wenn das Team das ADR genehmigt, ergaenzt der Owner Zeitstempel, Version und Stakeholder-Liste. Anschliessend wird der Zustand auf **Accepted** aktualisiert.

ADRs und das daraus entstehende Decision Log bilden gemeinsam die vom Team getroffenen Entscheidungen und ihre Historie ab. Das Team nutzt ADRs moeglichst auch als Referenz in Code- und Architektur-Reviews. Neben Code Reviews, Design- und Implementierungsaufgaben sollten Teammitglieder ADRs auch bei strategischen Produktentscheidungen hinzuziehen.

Als gute Praxis sollte jede Softwareaenderung ein Peer Review durchlaufen und mindestens eine Freigabe benoetigen. Im Code Review kann es vorkommen, dass eine Aenderung gegen ein oder mehrere ADRs verstoess. Dann bittet die reviewende Person die Autorin oder den Autor der Codeaenderung um Anpassung und verweist auf das betreffende ADR. Nach der Anpassung kann der Code freigegeben und in den Hauptzweig gemergt werden.

## ADR-Review-Prozess

Das Team sollte ADRs nach Annahme oder Ablehnung als unveraenderliche Dokumente behandeln. Aenderungen an einem bestehenden ADR erfordern ein neues ADR, einen eigenen Review-Prozess und eine erneute Genehmigung. Wenn das Team das neue ADR akzeptiert, sollte der Owner den Status des alten ADR auf **Superseded** setzen.
