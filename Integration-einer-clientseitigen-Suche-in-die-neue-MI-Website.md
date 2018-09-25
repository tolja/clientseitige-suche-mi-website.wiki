# Abstract

In diesem Wiki werden Optionen für die Integration einer clientseitigen Suchfunktion in die MI Website 2018 beschrieben und diskutiert, welche der Optionen dafür infrage kommen. Die Website wird durch einen Static Page Generator (Hugo) erstellt. In diesem Fall wurde als Lösung das Framework hugo-lunr verwendet. 

# Optionen

Für die Integration einer Suche in eine Hugo-Website stehen verschiedene Möglichkeiten zur Verfügung. Bereits auf der Hugo-Website werden Beispiele genannt (https://gohugo.io/tools/search/). Die Lösungen basieren auf der Erstellung eines Index der statischen Hugo-Seiten mit Tools wie Grunt oder Gulp. Auch auf ein npm-Script namens hugo-lunr (https://www.npmjs.com/package/hugo-lunr) wird verwiesen. Als weitere Möglichkeiten werden Fuse.js (http://fusejs.io/) und Algolia (https://www.algolia.com/) genannt. 

# Lösung

In Hugo lässt sich eine Suchfunktion relativ einfach implementieren. Dazu müssen zunächst die Output-Formate in der `config.toml` z.B. um JSON ergänzt werden. Somit ist es möglich, alle Seiten ohne zusätzliche Tools in einer JSON-Datei gesammelt zu indexieren und dabei bestimmte Felder oder Seiten auszuschließen. Dadurch ist es nicht notwendig, den Index mit Grunt oder Gulp zu generieren.

Um die Indexierung anzustoßen, wird die Datei `index.json` im Ordner `layouts/_default` mit folgendem Inhalt definiert: 

> {{- $.Scratch.Add "index" slice -}}

Bedeutung: "Füge folgende Werte zu der Datei `index` hinzu:". Scratch ist bei Hugo das Page-Objekt.

> {{- range where .Site.Pages "Type" "not in"  (slice "json") -}}

Alle Seiten, die nicht den Typ `JSON` haben (da wir mit den JSON-Varianten der Seiten im Script arbeiten)

> {{- $.Scratch.Add "index" (dict "uri" .Permalink "title" .Title "content" .Plain "kuerzel" .Params.kuerzel "sprache" .Params.sprache) -}}

Elemente, die der Datei `index` hinzugefügt sollen. Später wichtig für die Suche nach entsprechenden Stichwörtern (z.B. Kürzel von Modulen mit `.Params.kuerzel`)

> {{- end -}}
> {{- $.Scratch.Get "index" | jsonify -}}

`jsonify`: Enkodiere das gegebene Objekt in `JSON`

Die Suchfunktion selber wird im Beispiel mit lunr.js (https://lunrjs.com) durchgeführt. Dazu muss die Script-Bibliothek eingebunden werden und eine Seite für die Suche erstellt werden. Die Seite wurde erstellt unter `content/search/_index.md`, wobei der Inhalt der Seite unter `layouts/_default/search.html` definiert wurde. 

In der `search.html` ist die Suchmaske selbst definiert sowie eine Liste für die Darstellung der Suchergebnisse definiert. Die Suchergebnisse selbst werden in der `main.js`-Datei im Ordner `static/js` aus der `index.json` zusammengestellt. Der Code dafür stammt aus dem Github Gist, das auf der Hugo-Webseite verlinkt wurde (https://gist.github.com/sebz/efddfc8fdcb6b480f567). 

# Abwägung

**Vorteile der Lösung**

Die Vorteile dieser Lösung bestehen darin, dass kein zusätzliches Grunt, Gulp oder NPM-Script notwendig ist. Teilweise wurden dabei auch Bilder in base64 indexiert, nach denen definitiv keiner suchen würde. Dennoch ist die aktuell generierte `index.json` 1.4MB groß und kostet wertvolle Übertragungskapazität. Man kann hier mit Caching versuchen Abhilfe zu schaffen, doch bei einer erneuten Aktualisierung der Seite müsste vom Browser eine neue index.json heruntergeladen werden. Bei viel Inhalt und einer sehr großen Webseite könnte diese Datei unter Umständen mehrere MB groß sein. Ohne Index der Seite ist es jedoch nicht möglich eine Suche durchzuführen. 

**Fuse.js**

Bei fuse.js handelt es sich um ein ähnliches Tool wie lunr. Die Implementierung mit lunr erschien etwas einfacher für den Prototyp. Fuse.js hätte ebenso, äquivalent zu lunr, verwendet werden können.

**Google**

Bei der Implementierung einer externen Suche, z.B. mit Google, würde man von Google alle Seiten indexieren lassen und hätte zwar weniger zu übertragende Daten, aber man müsste bezüglich des Datenschutzes aufpassen. Dazu kommt, dass Google oft Werbeanzeigen in den Suchergebnissen anzeigt, die potenzielle Besucher der Webseite, auf der die Suche eingebunden ist, verwirren oder zu der entsprechenden Werbung leiten könnte. 

**Algolia**

Die kommerzielle Variante mit Algolia wurde erst gar nicht versucht zu implementieren, da die bereitgestellten Funktionalitäten als nicht benötigt erachtet wurden. 