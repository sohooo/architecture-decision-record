# [000] Titel
*Vergib jedem ADR eine Nummer, damit es leicht referenzierbar und katalogisierbar ist.* \
*HINWEIS: Alle kursiv gesetzten Texte sind Hinweise und sollten in der produktiven Fassung entfernt werden.*

## Status - ENTWURF / AKTIV / VERALTET durch [000] / ERSETZT [000]

## Kontext
*Beschreibe kurz das Problem oder die Probleme, die dieses ADR adressiert, und warum diese Probleme bestehen.*

## Beschlossener Ansatz
*Beschreibe die architektonisch wesentliche Entscheidung, die getroffen wurde oder getroffen werden soll, und wie sie die im Abschnitt Kontext beschriebenen Probleme adressiert.*

## Konsequenzen
*Welche Auswirkungen hat diese Entscheidung auf die Architekturmerkmale und die funktionalen Anforderungen des Systems?*

## Governance
*Wie werden die Ergebnisse dieser Entscheidung ueberwacht?* \
*Wie wird sichergestellt, dass diese Entscheidung eingehalten wird?*

## Optionenanalyse
*Falls sinnvoll, fuege eine Trade-off-Analyse hinzu oder verlinke sie, die zur Entscheidung in diesem Dokument gefuehrt hat.*

### Legende
*Optional: Biete Stakeholdern visuelle Hilfen, um positive und negative Trade-offs schnell zu erkennen, etwa einfache Ampelmarkierungen mit positivem oder negativem Praefix.*

Ein <span style="background-color:#4bce97; color:black;">gruener</span> Hintergrund zeigt eine gute Passung an; ueber <span style="background-color:#f1c232; color:black;">gelb</span> wird die Passung schlechter, und <span style="background-color:#e06666; color:black;">rot</span> steht fuer die schlechteste Passung. \
\+ kennzeichnet einen positiv wirkenden Kommentar \
\- kennzeichnet einen negativ wirkenden Kommentar

### Ueberblick auf hoher Ebene
*Wie gut passt jede Option auf den ersten Blick zum Problemkontext?*

<table>
  <thead>
    <tr>
      <th>Zusammenfassung</th>
      <th>Option 1</th>
      <th>Option 2</th>
      <th>Option 3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i>Umsetzungsaufwand</i></td>
      <td>
        <span style="background-color:#4bce97; color:black; padding-right:5px">
          + Sehr einfach
        </span>
      </td>
      <td>
        <span style="background-color:#f1c232; color:black; padding-right:5px">
            - Anspruchsvoll
        </span>
      </td>
      <td>
        <span style="background-color:#e06666; color:black; padding-right:5px">
            - Grosse Umsetzung mit Bedarf an Expertenwissen
        </span>
      </td>
    </tr>
    <tr>
      <td><i>Zeitrahmen</i></td>
      <td>
        <span style="background-color:#4bce97; color:black; padding-right:5px">
            + Sehr schnell
        </span>
      </td>
       <td>
        <span style="background-color:#f1c232; color:black; padding-right:5px">
            - Eher langsam
        </span>
      </td>
      <td>
        <span style="background-color:#e06666; color:black; padding-right:5px">
            - Sehr langsam
        </span>
      </td>
    </tr>
    <tr>
      <td><i>Strategischer Wert</i></td>
      <td>
        <span style="background-color:#e06666; color:black; padding-right:5px">
            - Kein strategischer Wert, rein taktisch
        </span>
      </td>
       <td>
        <span style="background-color:#f1c232; color:black; padding-right:5px">
            + Verbessert das Kund:innen-Onboarding leicht
        </span>
      </td>
      <td>
        <span style="background-color:#4bce97; color:black; padding-right:5px">
            + Ideal fuer die bevorstehende Fusion
        </span>
      </td>
    </tr>
  </tbody>
</table>

### Funktionale Anforderungen
*Wie gut erfuellt jede moegliche Option die gewuenschten funktionalen Anforderungen?*

<table>
  <thead>
    <tr>
      <th>Szenario</th>
      <th><i>Option 1</i></th>
      <th><i>Option 2</i></th>
      <th><i>Option 3</i></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i>Szenario 1</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><i>Szenario 2</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><i>Szenario 3</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

*Optional: Fuege weitere Zeilen oder eine weitere Tabelle hinzu, um bekannte kuenftige Szenarien abzudecken.*

### Nichtfunktionale Anforderungen
*Wie gut passt jede moegliche Option zu den gewuenschten Architekturmerkmalen?*
*Hinweis: "Architekturmerkmale" waere oft der passendere Titel, aber passe die Sprache an eure Fachdomäne an.*

<table>
  <thead>
    <tr>
      <th>Architektur-<br/>merkmal</th>
      <th><i>Option 1</i></th>
      <th><i>Option 2</i></th>
      <th><i>Option 3</i></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i>Skalierbarkeit</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><i>Performance</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><i>Verfuegbarkeit</i></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

*Optional: Ergaenze oder verlinke Definitionen der Architekturmerkmale, so wie sie fuer euer Unternehmen oder Produkt gelten.*
