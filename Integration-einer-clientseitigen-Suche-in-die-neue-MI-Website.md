# Optionen

Für die Integration einer Suche in eine Hugo-Website stehen verschiedene Möglichkeiten zur Verfügung. Bereits auf der Hugo-Website werden Beispiele genannt (https://gohugo.io/tools/search/). Die Lösungen basieren auf der Erstellung eines Index der statischen Hugo-Seiten mit Tools wie Grunt oder Gulp. Auch auf ein npm-Script namens hugo-lunr (https://www.npmjs.com/package/hugo-lunr) wird verwiesen. 

# Lösung

Hugo bietet aber auch eine einfachere Möglichkeit. Diese besteht darin, die Output-Formate in der `config.toml` z.B. um JSON zu ergänzen. Somit ist es möglich, alle Seiten ohne zusätzliche Tools in einer JSON-Datei gesammelt zu indexieren und dabei bestimmte Felder oder Seiten auszuschließen. 

Dazu wird die Datei `index.json` im Ordner `layouts/_default` mit folgendem Inhalt definiert: 

> {{- $.Scratch.Add "index" slice -}}

Fügt folgende Werte zu der Datei `index` hinzu:

> {{- range where .Site.Pages "Type" "not in"  (slice "json") -}}

Alle Seiten, die nicht den Typ `JSON` haben, da wir mit den JSON-Varianten der Seiten im Script arbeiten. 

> {{- $.Scratch.Add "index" (dict "uri" .Permalink "title" .Title "content" .Plain "kuerzel" .Params.kuerzel "sprache" .Params.sprache) -}}

Elemente, die der Datei `index` hinzugefügt sollen. Später wichtig für die Suche nach entsprechenden Stichwörtern

> {{- end -}}
> {{- $.Scratch.Get "index" | jsonify -}}

Die Suchfunktion selber wird im Beispiel mit lunr.js (https://lunrjs.com) durchgeführt. Dazu muss die Script-Bibliothek eingebunden werden und eine Seite für die Suche erstellt werden. Die Seite wurde erstellt unter `content/search/_index.md`, wobei der Inhalt der Seite unter `layouts/_default/search.html` definiert wurde. 

In der `search.html` ist die Suchmaske selbst definiert sowie eine Liste für die Darstellung der Suchergebnisse definiert. Die Suchergebnisse selbst werden in der `main.js`-Datei im Ordner `static/js` aus der `index.json` zusammengestellt. Der Code dafür stammt aus dem Github Gist, das auf der Hugo-Webseite verlinkt wurde (https://gist.github.com/sebz/efddfc8fdcb6b480f567). 

