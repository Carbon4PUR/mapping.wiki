# Funktionierendes Beispiel
Alle nötigen Dateien sind unter [[examples/geojson_lines|https://github.com/Carbon4PUR/mapping/tree/testGlobalModel/examples/geojson_lines]] in der Branch "testGlobalModel" zu finden.

# Format des geojson

```json
{
    "features": [
      {
        "properties": {
          "id": 1678848,
          "color": "#FF8800",
          "name": "Ludwigshafen-Karlsruhe-Pipeline-Propylene",
          "ort": "Ludwigshafen",
          "type": [
            7,
            54
          ],
          "diameter": 30,
          "flow": 100
        },
        "geometry": {
          "coordinates": [
            [
              8.432187,
              49.495614
            ],
            [
              8.336459999999999,
              49.05311
            ]
          ],
          "type": "LineString"
        },
        "type": "Feature"
      },
      ...
    ]
}
```

Die Funktion für die Darstellung muss nur leicht angepasst werden:
```js
function showDataLayer(data) {
    map.lineLayer = L.geoJson(data, {
        style: function (feature) {
            return {
                weight: feature.properties.diameter / 10,
                color: feature.properties.color
            }

        },
        onEachFeature: function (feature, layer) {
            var popup = L.popup();
            popup.setContent('text');
            layer.on('click', function (e) {
                L.popup()
                    .setLatLng(e.latlng)
                    .setContent(`<h2>${layer.feature.properties.name}</h2>
            <i>${layer.feature.properties.ort}</i>
            <br><b>Diameter:</b> ${layer.feature.properties.diameter}
            <br><b>Flow:</b> ${layer.feature.properties.flow}`)
                    .openOn(map);
            });
        }
    }).addTo(map)
}
```