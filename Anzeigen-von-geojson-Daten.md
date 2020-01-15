# Funktionierendes Beispiel

Alle nötigen Dateien sind unter [[examples/geojson|https://github.com/Carbon4PUR/mapping/tree/testGlobalModel/examples/geojson]] in der Branch "testGlobalModel" zu finden.

# Format einer einfachen geojson-Datei

```json
{
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": {
            "FacilityName": "Chemiepark Linz",
            "CountryName": "Austria",
            "ePipeline": "0",
            "hasEthylene": "0",
            "hasEthyleneOxide": "0",
            "pPipeline": "0",
            "hasPropylene": "0",
            "hasPropyleneOxide": "0",
            "Comments": "",
            "color": "blue"
          },
          "geometry": {
            "type": "Point",
            "coordinates": [
              14.3320535,
              48.2886041
            ]
          }
        },
        {
          "type": "Feature",
          "properties": {
            "FacilityName": "Schwechat",
            "CountryName": "Austria",
            "ePipeline": "1",
            "hasEthylene": "1",
            "hasEthyleneOxide": "",
            "pPipeline": "1",
            "hasPropylene": "1",
            "hasPropyleneOxide": "",
            "Comments": "https://www.borealisgroup.com/schwechat/standort/produktionsanlagen",
            "color": "blue"
          },
          "geometry": {
            "type": "Point",
            "coordinates": [
              16.4763778,
              48.1409268
            ]
          }
        }
      ]
}
```
Eine geojson-Datei enthält eine Sammlung an "features", die eine Geometrie (in diesem Fall einen Punkt mit Geokoordinaten) und Eigenschaften haben. Es können beliebige Eigenschaften definiert werden.

#Laden in die Karte
Eine komplette Datei kann relativ einfach mit folgender Funktion geladen werden:
```js
function showDataLayer(data){
     L.geoJson(data, {
                    pointToLayer: function (feature, latlng) {
                        return L.circleMarker(latlng, {
                            radius: 50,
                            color: feature.properties.color,
                            fillColor: feature.properties.color,
                            weight: 1,
                            opacity: 0.7,
                            fillOpacity: 0.4
                        }).bindPopup(addPopupHandler(feature))
                    }
                }).addTo(map)
}
function addPopupHandler(feature) {
  return `<h2>${feature.properties.FacilityName}</h2>
         ${feature.properties.CountryName}`
}

fetch('data.json')
  .then(
     (response) => {
       return response.json()
     },
     (reject) => {
        console.error(reject)
      })
  .then(showDataLayer)
```

circleMarker haben eine feste Pixelgröße auf dem Bildschirm, egal in welchem Zoom-Level man sich befindet. Wenn man einen Kreis mit einer geografischen Größe (in Metern) haben will, kann man die Funktion wie folgt anpassen:
```js
return L.circle(latlng, 4000, { // radius expected in m
                fillColor: feature.properties.color,
                weight: 0,
                fillOpacity: 0.4
            })
```