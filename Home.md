# Arena-Orden-Karte für Pokémon GO

- Webseite: [`https://pokebyte.github.io/gymbadgemap/`](https://pokebyte.github.io/gymbadgemap/)
- Informationen: [`https://github.com/pokebyte/gymbadgemap/wiki`](https://github.com/pokebyte/gymbadgemap/wiki)
- Quellcode: [`https://github.com/pokebyte/gymbadgemap`](https://github.com/pokebyte/gymbadgemap)

## Inhalt

- [Benutzung der Karte](#benutzung-der-karte)
    - [Orden eintragen](#orden-eintragen)
    - [Daten speichern](#daten-speichern)
    - [Weitere Funktionen](#weitere-funktionen)
- [Weitere Arenen hinzufügen](#weitere-arenen-hinzufügen)
    - [Arenen von gomap hinzufügen](#arenen-von-gomap-hinzufügen)
    - [Arenen von gymhuntr hinzufügen](#arenen-von-gymhuntr-hinzufügen)
- [Entwicklung](#entwicklung)

## Benutzung der Karte

Willkommen, Pokémon-GO-Spieler!

Mit dieser Karte kannst du deine Arena-Orden im Blick behalten.

### Orden eintragen

Du kannst jede Arena anklicken und deinen Orden eintragen:

- Gold
- Silber
- Bronze
- Besucht (Hellgrün)
- Keiner (Dunkelgrün)

### Daten speichern

Wenn im Browser alles normal eingestellt ist, werden die Daten sofort automatisch auf deinem Gerät gespeichert. Alternativ kannst du im Menü in der oberen Ecke die Arenen und Orden als Datei abspeichern (`Exportieren`) und später wieder hochladen (`Importieren`). Diese Funktion kannst du auch verwenden, um die Daten auf ein anderes Gerät oder einen anderen Browser zu übertragen.

### Weitere Funktionen

- Im Menü kannst du einzelne Orden-Farben ausblenden.
- Im Suchfeld kannst du den Namen einer Arena eingeben, um die Arena auf der Karte anzuzeigen.
- Wenn du auf das Stecknadel-Symbol klickst, wird dein Standort auf der Karte angezeigt.

## Weitere Arenen hinzufügen

### Arenen von gomap hinzufügen

1. Verschiebe die Karte so, dass der Bereich mit den fehlenden Arenen im Fenster sichtbar ist.

2. Öffne das Menü oben links.

3. Klick auf `Von gomap laden`.

### Arenen von gymhuntr hinzufügen

1. Gehe auf [`gymhuntr.com`](https://gymhuntr.com/).

2. **Während** die Seite `gymhuntr` im Vordergrund offen ist, drücke `F12`.
    - Im dem Fenster mit `gymhuntr` (**nicht** in dem Fenster mit dieser Anleitung) sollte ein Menü aufklappen (meist unten oder rechts).

3. Klicke auf `Konsole`, falls dieser Bereich noch nicht ausgewählt ist.
    - In dem Menü sollte ein Eingabefeld blinken: `> |` oder `>> |`

4. Bewege die Karte so, dass alle gewünschten Arenen im Fenster sichtbar sind. Falls einige Arenen noch nicht angezeigt werden, klicke in das Gebiet auf der Karte und warte, bis sie erscheinen.

5. Kopiere den Code aus diesem Kasten:

```javascript
var gyms = [];
var gymElements = Array.prototype.slice.call(document.getElementsByClassName('gym'));

gymElements.forEach(function(element) {
    element.click();
    var gym = {
        _name: document.getElementsByClassName('label-success')[0].innerHTML.replace(/\"/g, ''),
        _coordinates: document.getElementsByClassName('btn-primary')[2].href.split('/')[6].split(','),
        _id: document.getElementsByClassName('btn-primary')[3].href.split('/')[4]
    };
    for (var i = 0; i < gym._coordinates.length; i++) {
        gym._coordinates[i] = parseFloat(gym._coordinates[i]);
    }
    document.getElementsByClassName('btn-default')[1].click();
    gyms.push(gym);
});

var file = new Blob(
    [JSON.stringify({gyms: gyms})],
    {type: 'application/json'}
);
var url = window.URL.createObjectURL(file);

var link = document.createElement('a');
link.href = url;
link.style = 'display: none;';
link.download = 'gymhuntr.json';

document.body.appendChild(link);
link.click();
document.body.removeChild(link);
```

6. Füge den kopierten Code in das Eingabefeld ein.

7. Drücke `Enter`, um den Code zu starten.
    - Es sollte sich ein Fenster öffnen, um die Datei `gymhuntr.json` mit den Arenen herunterzuladen.

8. Diese Datei kannst du in der [Arena-Orden-Karte](https://pokebyte.github.io/gymbadgemap/) über das Menü importieren.
    - Wenn du mir die Datei schickst, kann ich die Arenen für alle Spieler zur Standard-Auswahl hinzufügen.

## Entwicklung

Offene Aufagben:

- Datum für jede Arena anzeigen
- Mehr Standard-Arenen hinzufügen
- ...
