# Templates

## Was sind Templates in Django
Templates sind Html Dateien in welchen Programmcode stehen kann.
Bevor die View an den Benutzer zurückgegeben wird, wird der Programmcode innerhalb der Datei ausgewertet.

## Welche Komponenten gibt es?
Man unterscheidet zwischen 4 Komponenten:
1. Variablen
2. Filter
3. Tags
4. Kommentare

### Variablen
Variablen sind recht selbsterklärend der Inhalt wird beim auswerten durch den Inhalt der Variable ersetzt.
```
<p> {{ Model.Name }} </p>
```
In diesem Beispiel wird ein p-Tag erstellt welche als Content den Inhalt der Variable von Model.Name hat.
Nicht nur Variable Inhalte können angezeigt werden es kann auch Logik implementiert werden in form von if/else und for-Schleifen.
[Hier](https://docs.djangoproject.com/en/4.0/ref/templates/language/#variables) mehr dazu.


### Filter
Filter wie schon im Namen steckt filtern den Inhalt einer Vairable.
```
{{ value|lower }}
```
In diesem Beispiel wird der "lower" Filter verwendet, welcher alle Großbuchstaben der Variable in Kleinbuchstaben verwandelt.
Eine volle liste aller Filter ist [hier](https://docs.djangoproject.com/en/4.0/ref/templates/builtins/#built-in-filter-reference) zu finden.

### Tags
Tags sind im Gegensatz zu Variablen die Logik implementation. Django bietet hier vorgefertigte.
[Hier](https://docs.djangoproject.com/en/4.0/ref/templates/builtins/#built-in-tag-reference) ist eine liste aller von Django vorgefertigten Tags





