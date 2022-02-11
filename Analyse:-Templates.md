# Templates

## Was sind Templates in Django
Templates sind Html Dateien in welchen Programmcode stehen kann.
Bevor die View an den Benutzer zurückgegeben wird, wird der Programmcode innerhalb der Datei ausgewertet.

## Welche Komponenten gibt es?
Man unterscheidet zwischen 4 Komponenten:
1. Variablen
2. Tags
3. Filter
4. Kommentare

### Variablen
Variablen sind recht selbsterklärend der Inhalt wird beim auswerten durch den Inhalt der Variable ersetzt.
```
<p> {{ Model.Name }} </p>
```
In diesem Beispiel wird ein p-Tag erstellt welche als Content den Inhalt der Variable von Model.Name hat.








