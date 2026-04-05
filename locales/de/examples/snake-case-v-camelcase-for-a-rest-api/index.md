# Architecture Decision Record: snake_case vs. camelCase fuer eine REST-API

Entscheidung: Fuer REST-API-Endpunkte wird die Namenskonvention `snake_case` verwendet.

Status: Akzeptiert.

## Kontext

Bei Benennungskonventionen fuer REST-APIs sind zwei Formate besonders verbreitet: `snake_case` und `camelCase`. Bei `snake_case` werden die Woerter eines Namens durch Unterstriche getrennt, waehrend bei `camelCase` das erste Wort kleingeschrieben wird und jedes weitere Wort mit einem Grossbuchstaben beginnt. Diese Entscheidung legt fest, welche Benennungskonvention fuer die REST-API verwendet werden soll.

## Entscheidungstreiber

- Konsistenz mit bereits vorhandenen Namenskonventionen im Projekt

- Lesbarkeit und Klarheit fuer alle, die mit der API arbeiten

- Ausrichtung an gaengigen Best Practices fuer REST-API-Benennung

- Einfache Umsetzung und Wartung

## Entscheidung

Fuer REST-API-Endpunkte wird die Namenskonvention `snake_case` verwendet. Diese Wahl wird durch die folgenden Faktoren getragen:

1. **Konsistenz**: Das Projekt verwendet bereits fuer alle Endpunkte `snake_case`. Es ist sinnvoll, diese Konvention beizubehalten, um Konsistenz ueber das gesamte Projekt hinweg sicherzustellen.

2. **Lesbarkeit und Klarheit**: `snake_case` ist leichter lesbar und einfacher zu verstehen. Die Unterstriche trennen die Woerter deutlich, was das Erfassen der Bedeutung erleichtert.

3. **Ausrichtung an gaengigen Praktiken**: `snake_case` ist in der Branche weit verbreitet und gilt fuer REST-APIs oft als gute Praxis. Damit ist es eine naheliegende Wahl fuer dieses Projekt.

4. **Einfache Umsetzung und Wartung**: Das Festhalten an der bestehenden Konvention ist einfacher umzusetzen und zu warten, weil sonst vorhandener Code und vorhandene Dokumentation angepasst werden muessten.

## Konsequenzen

Diese Entscheidung bringt potenzielle Folgen mit sich.

* Wenn neue Teammitglieder mit `snake_case` nicht vertraut sind, kann das zunaechst zu Verwirrung oder Fehlern fuehren. Da `snake_case` jedoch weit verbreitet ist, ist dieses Risiko gering.

* Wenn im Projekt andere Werkzeuge oder Frameworks eingesetzt werden, die stark auf `camelCase` ausgerichtet sind, kann zusaetzlicher Aufwand fuer die Umwandlung zwischen den Konventionen entstehen. Da das Projekt jedoch klar auf `snake_case` standardisiert ist, ist das kein grosser Nachteil.

Insgesamt fuehrt die Entscheidung fuer `snake_case` bei REST-API-Endpunkten zu einem konsistenten, lesbaren und branchenueblichen Ansatz, der einfach umzusetzen und zu warten ist.

<h6>Hinweis: Diese Seite wurde urspruenglich mit ChatGPT erzeugt und anschliessend fuer Klarheit und Format ueberarbeitet.</h6>
