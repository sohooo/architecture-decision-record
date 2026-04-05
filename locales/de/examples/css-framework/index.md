# Architecture Decision Record: CSS-Framework

Inhalt:

- [Zusammenfassung](#zusammenfassung)
  - [Thema](#thema)
  - [Entscheidung](#entscheidung)
  - [Status](#status)
- [Details](#details)
  - [Annahmen](#annahmen)
  - [Randbedingungen](#randbedingungen)
  - [Positionen](#positionen)
  - [Argumentation](#argumentation)
  - [Implikationen](#implikationen)
- [Bezug](#bezug)
  - [Verwandte Entscheidungen](#verwandte-entscheidungen)
  - [Verwandte Anforderungen](#verwandte-anforderungen)
  - [Verwandte Artefakte](#verwandte-artefakte)
  - [Verwandte Prinzipien](#verwandte-prinzipien)
- [Notizen](#notizen)

## Zusammenfassung

### Thema

Wir wollen ein CSS-Framework fuer unsere Webanwendungen einsetzen:

  * Wir wollen eine schnelle und zuverlaessige User Experience auf allen gaengigen Browsern und Bildschirmgroessen.

  * Wir wollen schnelle Iterationen bei Design, Layout, UI und UX.

  * Wir wollen responsive Anwendungen, insbesondere fuer kleine Bildschirme wie Mobilgeraete, grosse Bildschirme wie 4K-Widescreens und dynamische Bildschirme wie drehbare Displays.

### Entscheidung

Wir entscheiden uns fuer Bulma.

### Status

Entschieden. Offen fuer neue CSS-Framework-Optionen, falls sich bessere Alternativen ergeben.

## Details

### Annahmen

Wir wollen moderne, schnelle, zuverlaessige und responsive Webanwendungen bauen.

Typische moderne Webanwendungen reduzieren oder vermeiden den Einsatz von jQuery aus mehreren Gruenden:

  * Modernes JavaScript uebernimmt nach und nach viele Faehigkeiten, die jQuery bisher bereitgestellt hat. Dadurch wird jQuery weniger noetig, und es gibt bessere, schnellere und kleinere Module fuer gezielte Einsatzzwecke.

  * Der breite Ansatz von jQuery basiert auf direkter DOM-Manipulation. Das ist fuer moderne JavaScript-Frameworks wie React, Vue oder Svelte eher ein Anti-Pattern.

  * jQuery stoert sich selbst, wenn es doppelt geladen wird, und aehnliche Probleme treten ebenfalls auf.

### Randbedingungen

Wenn wir ein CSS-Framework waehlen, das jQuery verwendet, muessen wir jQuery mit importieren. Semantic UI nutzt zum Beispiel jQuery, Tachyons dagegen nicht.

Wenn wir ein sehr minimales CSS-Framework waehlen, verzichten wir auf Komponenten, die wir jetzt oder bald benoetigen koennten. Semantic UI bietet zum Beispiel ein Bildkarussell, Tachyons nicht.

### Positionen

Wir haben auch die Option betrachtet, ganz auf ein Framework zu verzichten. Das erscheint weiterhin machbar, insbesondere weil CSS Grid bereits einen grossen Teil dessen liefert, was wir fuer das Projekt benoetigen.

Wir haben viele CSS-Frameworks mit einer schnellen Shortlist-Triage betrachtet: Bootstrap, Bulma, Foundation, Materialize, Semantic UI, Tachyons und weitere. Fuer die tiefere Pruefung blieben zwei Kandidaten uebrig: Semantic UI, weil es den semantischsten Ansatz hat, und Bulma, weil es den leichtgewichtigsten Ansatz mit den Komponenten bietet, die wir aktuell wollen.

Wir haben Semantic UI betrachtet. Es bringt viele Komponenten mit, darunter solche, die wir fuer unser Projekt brauchen, etwa Tabs, Grids und Buttons. Wir haben einen Piloten mit Semantic UI auf zwei Wegen durchgefuehrt: ueber typische CDN-Dateien und ueber NPM-Repositories. Auf einer statischen HTML-Seite war Semantic UI erfolgreich einsetzbar, innerhalb unseres Zeitfensters konnten wir es aber nicht erfolgreich in einer JavaScript-SPA zum Laufen bringen, hauptsaechlich wegen jQuery-Ladeproblemen. Ausserdem haben wir gesehen, dass andere Entwicklerinnen und Entwickler seit Jahren nach einer jQuery-freien Version fragen. Die Maintainer lehnen das bislang ab und argumentieren, dass eine jQuery-freie Version zu aufwaendig waere.

Beispiel mit Semantic UI:

```html
<div class="ui top attached tabular menu">
  <a class="item">Alpha</a>
  <a class="item">Bravo</a>
</div>
```

Wir haben Bulma betrachtet. Bulma bietet viele aehnliche Faehigkeiten wie Semantic UI, wenn auch weniger ausgefeilte Komponenten. Bulma ist mit modernen Techniken umgesetzt, insbesondere ohne jQuery. Zusaetzlich gibt es einige Drittanbieter-Komponenten, von denen wir moeglicherweise einzelne einsetzen wollen.

Beispiel mit Bulma:

```html
<div class="tabs">
  <ul>
    <li><a>Alpha</a></li>
    <li><a>Bravo</a></li>
  </ul>
</div>
```

### Argumentation

Wie oben beschrieben.

Konkret sehen wir bei Semantic UI Warnsignale sowohl technologisch, also die vielen jQuery-Touchpoints, als auch auf Ebene der Produktfuehrung, also die klare Ablehnung eines jQuery-freien Weges statt einer Roadmap, kontinuierlicher Verbesserung oder eines Finanzierungsansatzes.

### Implikationen

Wenn wir ein gutes CSS-Framework ohne jQuery einsetzen, ist das insgesamt hilfreich und positiv fuer unsere Architektur.

## Bezug

### Verwandte Entscheidungen

Das gewaehlte CSS-Framework kann Einfluss auf die Testbarkeit haben.

### Verwandte Anforderungen

Wir wollen schnell eine rein moderne Anwendung ausliefern.

Wir wollen keine Zeit in aeltere Frameworks, insbesondere Semantic UI, und aeltere Abhaengigkeiten wie jQuery investieren.

### Verwandte Artefakte

Betroffen ist das uebliche HTML, das das CSS verwenden wird.

### Verwandte Prinzipien

Leicht reversibel.

Need for speed.

## Notizen

Beliebige Notizen hier.
