# Funktionierendes Beispiel:

Alle nötigen Dateien sind unter [[examples/min_map|https://github.com/Carbon4PUR/mapping/tree/testGlobalModel/examples/min_map]] in der Branch "testGlobalModel" zu finden.
Diese können lokal gespeichert (download zip) und dann die index.html mit dem Browser geöffnet werden.
Man kann diese auch in ein neues repository kopieren und dort als **github pages** einrichten.
# HTML

Eine html-Datei (am besten index.html) erstellen, mit mindestens folgendem Inhalt:

```html
<!DOCTYPE html>
<html lang="en-EN">
<head>
	<title>Hier den Titel eintragen</title>
	<link href="vendor/leaflet.css" rel="stylesheet" />
	<link href="index.css" rel="stylesheet">
</head>
<body>
<!-- Map takes whole screen -->
	<div id="map"></div>

	<script src="vendor/leaflet.js" defer></script>
	<script src="main.js"></script>
</body>
</html>
```
Dadurch wird leaflet als Karten-Bibliothek geladen sowie die eigenen CSS- und JavaScript-Dateien.
Die Leaflet-Dateien müssen im Ordner "vendor" vorhanden sein.
_N.B. ein lokales Laden wird aus Datenschutzgründen bevorzugt, ein Laden über ein CDN (content delivery network) ist aber auch möglich._

# CSS
Die Datei index.css muss im Minimalfall nur einen Eintrag enthalten:
```css
#map {
  position: absolute;
  top: 0;
  bottom: 0;
  right: 0;
  left: 0;
}
```
_N.B.: wenn eine Sidebar genutzt wird, muss hierfür links 40px eingetragen werden_

# JavaScript
Zum Anzeigen einer Karte kann folgender Code verwendet werden:
```js
// define global variables
let map, format1Dec, formatSI

function showMap() {
    /* allows us to create filters within a Leaflet GeoJSON layer */
    L.GeoJSON.include({
        setFilter: function (originalData, _) {
            this.options.filter = _
            this.clearLayers()
            this.addData(originalData)
            return this
        }
    })

    /* Set up the map with initial center and zoom level */
    map = L.map('map', {
        center: [51.65892, 6.41601], // roughly show Europe
        zoom: 5, // roughly show Europe (from 1 to 18 -- decrease to zoom out, increase to zoom in)
        scrollWheelZoom: false,
        zoomControl: false // to put the zoom butons on the right
    })

    L.control.zoom({
        position: 'topright'
    }).addTo(map)
    /* Carto light-gray basemap tiles with labels */
    map.light = L.tileLayer('https://cartodb-basemaps-{s}.global.ssl.fastly.net/light_all/{z}/{x}/{y}.png', {
        attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap<\/a>, &copy; <a href="https://carto.com/attribution">CARTO<\/a>, <a href="http://prtr.ec.europa.eu">E-PRTR</a>'
    })
    /* Current default map. Switch by puting the .addTo above */
    /* Thunderforest green tiles with more information */
    map.green = L.tileLayer('https://tile.thunderforest.com/neighbourhood/{z}/{x}/{y}.png?apikey=9a85f60a13be4bf7bed59b5ffc0f4d86', {
            attribution: 'Maps &copy; <a href="https://www.thunderforest.com">Thunderforest</a>, Data &copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>, <a href="http://prtr.ec.europa.eu">E-PRTR</a>'
        })
        .addTo(map)

    /* Add the zoom buttons */
    map.sidebar = L.control.sidebar('sidebar', {
        position: 'left'
    }).addTo(map)

    /* On the map, scrolling should zoom */
    map.on('focus', () => {
        map.scrollWheelZoom.enable()
    })
    /* Outside of the map, scrolling should not zoom */
    map.on('blur', () => {
        map.scrollWheelZoom.disable()
    })
}

document.addEventListener('DOMContentLoaded', (event) => {
    showMap()
})
```
_N.B.: hier wird die neue ECMAScript-Notation verwendet, die inzwischen von nahezu allen Browsern unterstützt wird._