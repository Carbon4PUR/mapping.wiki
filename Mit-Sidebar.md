# Dateien

Alle nötigen Dateien sind unter [[examples/map_sidebar|https://github.com/Carbon4PUR/mapping/tree/testGlobalModel/examples/map_sidebar]] in der Branch "testGlobalModel" zu finden.

# HTML
Zusätzlich wird die leaflet-sidebar2 Bibliothek geladen, und beispielhaft ein Tab definiert, in dem Text steht.
Das Info-Icon wird per svg inline definiert. Für das Styling wird Bulma verwendet.
```html
<!DOCTYPE html>
<html lang="en-EN">

<head>
	<title>Hier den Titel eintragen</title>
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<meta charset="utf-8">
	<link href="vendor/leaflet.css" rel="stylesheet" />
	<link rel="stylesheet" href="vendor/leaflet-sidebar2.min.css" />
	<!-- A CSS framework for easy styling -->
	<link href="vendor/bulma.min.css" rel="stylesheet" />
	<link href="index.css" rel="stylesheet">
</head>

<body>
	<svg aria-hidden="true" style="position: absolute; width: 0; height: 0; overflow: hidden;" version="1.1"
		xmlns="http://www.w3.org/2000/svg">
		<defs>
			<!-- Symbol definition -->
			<symbol id="icon-play3" viewbox="0 0 32 32">
				<title>play3</title>
				<path fill="#fff" d="M6 4l20 12-20 12z" transform="rotate(180 16 16)"></path>
			</symbol>
			<symbol id="icon-info" viewbox="0 0 23.625 23.625">
				<path fill="currentColor" d="M11.812,0C5.289,0,0,5.289,0,11.812s5.289,11.813,11.812,11.813s11.813-5.29,11.813-11.813
	  		S18.335,0,11.812,0z M14.271,18.307c-0.608,0.24-1.092,0.422-1.455,0.548c-0.362,0.126-0.783,0.189-1.262,0.189
	  		c-0.736,0-1.309-0.18-1.717-0.539s-0.611-0.814-0.611-1.367c0-0.215,0.015-0.435,0.045-0.659c0.031-0.224,0.08-0.476,0.147-0.759
	  		l0.761-2.688c0.067-0.258,0.125-0.503,0.171-0.731c0.046-0.23,0.068-0.441,0.068-0.633c0-0.342-0.071-0.582-0.212-0.717
	  		c-0.143-0.135-0.412-0.201-0.813-0.201c-0.196,0-0.398,0.029-0.605,0.09c-0.205,0.063-0.383,0.12-0.529,0.176l0.201-0.828
	  		c0.498-0.203,0.975-0.377,1.43-0.521c0.455-0.146,0.885-0.218,1.29-0.218c0.731,0,1.295,0.178,1.692,0.53
	  		c0.395,0.353,0.594,0.812,0.594,1.376c0,0.117-0.014,0.323-0.041,0.617c-0.027,0.295-0.078,0.564-0.152,0.811l-0.757,2.68
	  		c-0.062,0.215-0.117,0.461-0.167,0.736c-0.049,0.275-0.073,0.485-0.073,0.626c0,0.356,0.079,0.599,0.239,0.728
	  		c0.158,0.129,0.435,0.194,0.827,0.194c0.185,0,0.392-0.033,0.626-0.097c0.232-0.064,0.4-0.121,0.506-0.17L14.271,18.307z
	  		 M14.137,7.429c-0.353,0.328-0.778,0.492-1.275,0.492c-0.496,0-0.924-0.164-1.28-0.492c-0.354-0.328-0.533-0.727-0.533-1.193
	  		c0-0.465,0.18-0.865,0.533-1.196c0.356-0.332,0.784-0.497,1.28-0.497c0.497,0,0.923,0.165,1.275,0.497
	  		c0.353,0.331,0.53,0.731,0.53,1.196C14.667,6.703,14.49,7.101,14.137,7.429z" />
			</symbol>
		</defs>
	</svg>
	<!-- Map takes whole screen -->
	<div id="map"></div>

	<div id="sidebar" class="sidebar">
		<!-- Nav tabs -->
		<div class="sidebar-tabs">
			<ul role="tablist" id="maintablist">
				<li class="active" id="info-tab-li">
					<a href="#info-content" role="tab" aria-label="Information about the tool">
						<svg class="svgicon" viewbox="0 0 32 32">
							<use xlink:href="#icon-info"></use>
						</svg>
					</a>
				</li>
			</ul>
		</div>
		<!-- Tab panes -->
		<div class="sidebar-content" id="sidebarcontent">
			<div class="sidebar-pane active" id="info-content">
				<h1 class="sidebar-header">
					Carbon4PUR replication map
					<span class="sidebar-close" id="sidebar-close-info-span"><svg class="svgicon" viewbox="0 0 32 32">
							<use xlink:href="#icon-play3"></use>
						</svg></span>
				</h1>
				<h2>Information on this map</h2>
				<p>Hier kann man erklären, was die Karte macht. Als kleines Gimmick hier ein Button, um das Kartenlayout
					zu ändern:
				</p>
				<div class="filterGroup">
					<div class="buttons has-addons">
						<a class="button is-info is-small" id="map-layout-green">Blue-Green</a>
						<a class="button is-small" id="map-layout-light">Light Grey</a>
					</div>
				</div>
			</div>
		</div>
	</div>

	<script src="vendor/leaflet.js" defer></script>
	<script src="vendor/leaflet-sidebar2.min.js" defer></script>
	<script src="main.js"></script>
</body>

</html>
```
# CSS
Das Standard-Layout der Sidebar hat runde Ecken und Abstand vom Rand, ich will aber eine wirkliche Seitenleiste.
```css
#map {
    position: absolute;
    top: 0;
    bottom: 0;
    right: 0;
    left: 40px;
  }
  
body .sidebar, body .sidebar.sidebar-touch {
  background: rgb(240, 175, 67);
  border: 0 !important;
  border-radius: 0 !important;
  top: 0;
  bottom: 0;
  left: 0;
}
body .sidebar-tabs {
  background: grey;
}
.svgicon {
  margin: 7px;
  width: 30px;
  height: 30px;
}
.svgicon > use {
  width: 30px;
  height: 30px;
}
```
# JS
Das Sidebar-Objekt wird geladen und als Gimmick ein Layout-Objekt erstellt, dass ein Umschalten zwischen den Karten-Layouts erlaubt.
```js
// define global variables
let map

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

    /* Add the zoom buttons */
    L.control.zoom({
        position: 'topright'
    }).addTo(map)

    /* Set up a layout object with different map styles and a toggle function */
    map.layout = {
        items:{
            light: {
                layer: L.tileLayer('https://cartodb-basemaps-{s}.global.ssl.fastly.net/light_all/{z}/{x}/{y}.png', {
                    attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap<\/a>, &copy; <a href="https://carto.com/attribution">CARTO<\/a>, <a href="http://prtr.ec.europa.eu">E-PRTR</a>'
                }),
                button: document.getElementById('map-layout-light')
            },
            green: {
                layer: L.tileLayer('https://tile.thunderforest.com/neighbourhood/{z}/{x}/{y}.png?apikey=9a85f60a13be4bf7bed59b5ffc0f4d86', {
                    attribution: 'Maps &copy; <a href="https://www.thunderforest.com">Thunderforest</a>, Data &copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>, <a href="http://prtr.ec.europa.eu">E-PRTR</a>'
                }).addTo(map),
                button: document.getElementById('map-layout-green')
            }
        },
        toggle: function() {
            for(layout in map.layout.items){
                let l = map.layout.items[layout]
                l.button.classList.toggle('is-info')
                if(l.button.classList.contains('is-info')){
                    map.addLayer(l.layer)
                }
                else {
                    map.removeLayer(l.layer)
                }
            }
        }
    }
    for(layout in map.layout.items){
        let l = map.layout.items[layout]
        l.button.addEventListener('click', map.layout.toggle)
    }

    /* Add the sidebar */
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