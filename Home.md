# Geodaten und p5.js

## Datenformate 
Stark verbreitet ist das JSON Format. JSON bedeutet JavaScript Object Notation. 
Beispiel:

```js

{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {},
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              7.200336456298827,
              45.87566836664006
            ],
            [
              7.2035980224609375,
              45.876863490676165
            ],
            [
              7.206344604492188,
              45.88009019718566
            ],


```

JSON Files könnt ihr im Browser öffnen und mit einem JSON Formater Plugin Schritt für Schritt auf- und zuklappen. Das ist ideal, um die jeweilige File Struktur kennenzulernen. <br/>
Für Chrome: https://chrome.google.com/webstore/detail/json-formatter/gpmodmeblccallcadopbcoeoejepgpnb<br/>
Für Firefox: Firefox braucht kein Plugin<br/>
Beim Auf- und Zuklappen werdet ihr feststellen, dass das Format einerseits Array Strukturen enthält (eckige Klammern []) und andererseits Objekte (geschweifte Klammern {}). 
Arrayeinträge haben einen nummerischen Schlüssel (=key), Objekteinträge haben einen Namensschlüssel, um sie zu identifizieren. <br/>
Beispiel: https://raw.githubusercontent.com/digitalideation/dipro_data_2023/main/geojson-p5/switzerland.geojson
<br/>



Auf opendata.swiss könnt ihr gezielt nach Geodaten im JSON Format suchen. 
https://opendata.swiss/group/territory/?keywords_de=geodaten&res_format=JSON <br/>

Wenn ihr die Files im Detail studiert, so werdet ihr feststellen, dass es unterschiedliche Strukturen gibt: Geojson und Topojson.

### Geojson
Beispiel: https://raw.githubusercontent.com/digitalideation/dipro_data_2023/main/geojson-p5/switzerland.geojson <br/>
In diesem File findet ihr die Longituden und Latituden der Schweizergrenze. <br/>

Spezifikation: https://datatracker.ietf.org/doc/html/rfc7946

### Topojson
Beispiel: https://raw.githubusercontent.com/digitalideation/dipro_data_2023/main/topojson-p5/data/readme-swiss.json  <br/>
Eine TopoJSON-Topologie stellt eine oder mehrere Geometrien dar, die eine gemeinsame Abfolge von Positionen, Bögen (arcs) genannt, aufweisen. TopoSON ist komprimierter als GeoJSON, gemeinsame Grenzlinien werden bloss einmal gespeichert. <br/>

Spezifikation: https://github.com/topojson/topojson-specification


### Geometrie: FeatureCollection
Je nach Art der Daten kann es sich um Punkte (Bsp. Bäume), Linien (Bsp. Strassen) oder abgeschlossene Formen (Polygone oder Multipolygone) handeln. Um die Daten richtig darzustellen, ist es wichtig, sich ein Bild der Struktur zu machen. 

## p5 Example GeoJSON mit Polygon
Mit der preload Funktion die JSON Daten in eine globale Variable laden: 
```js
let geojson;
function preload() {
    geojson = loadJSON('switzerland.geojson');
}
```
Longitude und Latitude sind Masse, die sich auf die Erdkugel beziehen. Für eine Projektion in die Fläche müssen sie umgerechnet werden. 
Zu Projektionen:
* https://www.worldmapgenerator.com/en/
* https://de.wikipedia.org/wiki/Schweizer_Landeskoordinaten 

Am einfachsten ist es, die Umrechnung mit d3.js zu machen. 
d3.js im html File laden! 
```html

 <!-- import d3.js from d3js.org -->
 <script src="https://d3js.org/d3.v5.min.js"></script>
   
```
Dann kann die einzelne Koordinate umgerechnet werden:
```js
 let pos = projection([coord[0], coord[1]]);
 vertex(pos[0], pos[1]);
```

Loop durch die Filestruktur: 
Beim Loop durch die Filestruktur den Aufbau studieren. Das obige File enthält ein Array mit den Koordinaten, das Array wird so ausgelesen:

```js
for (let feature of geojson.features) {
            // Check the geometry type (e.g., Polygon)
            if (feature.geometry.type === 'Polygon') {
                // Extract the coordinates of the polygon
                let coords = feature.geometry.coordinates[0]; 
            }
}

```


## p5 Example TopoJSON mit Polygon und Multipolygon
TopJSON Files können mit der Topojson-Client Library in GeoJSON Files umgewandelt werden. 
Achtung (topojson-client.js funktioniert bloss mit einer älteren Version von d3.js). 
TopoJSON Client: https://raw.githubusercontent.com/digitalideation/dipro_data_2023/main/topojson-p5/libraries/topojson-client.js

```html
<!-- import d3.js from d3js.org -->
    <script src="https://d3js.org/d3.v3.min.js"></script>
     <!-- import topojson -->
    <script src="libraries/topojson-client.js"></script>
    
```
Projektion für d3:

```js
var projection = d3.geo.albers()
    .rotate([0, 0])
    .center([8.3, 46.8])
    .scale(16000)
    .translate([960 / 2, 600 / 2])
    .precision(.1);
```
File laden und mit topojson-client umwandeln.

```js
let swiss;
function preload() {
     swiss = loadJSON("data/readme-swiss.json");
}
//Umwandeln in setup!
//Dann ist man sicher, dass das File geladen ist
function setup() {
    createCanvas(960, 600);
    cantons = topojson.feature(swiss, swiss.objects.cantons);
    //console.log(cantons)
}

//Dann in der funktion draw durch die Struktur loopen
for (let j = 0; j < cantons.features.length; j++) {
       
        if (cantons.features[j].geometry.type === 'Polygon') {
            //do something
        }  else if (cantons.features[j].geometry.type === 'MultiPolygon') {
            //do something else
        }
```

## mappa.js
Die JavaScript Library mappa bietet die Möglichkeit, p5.js mit Mapbox (oder einem anderen Map Provider) zu kombinieren: 
* https://mappa.js.org/docs/tldr-p5.html
* https://mappa.js.org/docs/examples-mapbox.html

## turf.js
* http://turfjs.org/
Turf.js ist eine JavaScript Library, die viele Funktionen bereitstellt, um mit räumlichen Daten zu arbeitn: z.Bsp. das Zentrum eines Polygons, den kürzesten Weg zwischen zwei Punkten, ohne mit Hindernissen zu kollidieren etc.

## API Ninja fetch Data
Manchmal muss man Geodaten aus Adressen abfragen. Eine Möglichkeit dazu bietet die Google API, eine andere zum Beispiel API Ninja. 
Bei Abfragen auf externe Server beachten, dass diese Antwortszeiten haben. 

Das Schlüsselwort `await` vor einem Funktionsaufruf heisst, dass auf den Rückgabewert gewartet werden muss: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function <br/>

BeispielCode für API Ninja mit ChatGPT:

```js
let city="Bern";
let dataAdd=[];

const API_KEY="your-key"; //Auf https://api-ninjas.com/register einen eigenen Key lösen
const apiUrl = 'https://api.api-ninjas.com/v1/geocoding?city=' + city + '&country=CH'; 
    const customHeaders = {
      'Accept': 'application/json',
      'X-Api-Key': API_KEY
    };
await fetchData(apiUrl, customHeaders);
console.log(dataAdd)

async function fetchData(url, customHeaders) {
  try {
    const requestHeaders = new Headers({
      'Content-Type': 'application/json', // Example: Set the content type to JSON
      ...customHeaders, // Merge any additional headers provided as a parameter
    });

    // Use the fetch function to make an asynchronous HTTP request with custom headers
    const response = await fetch(url, {
      method: 'GET', // You can specify the HTTP method (GET, POST, etc.) here
      headers: requestHeaders,
    });

    // Check if the HTTP request was successful (status code 200)
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    // Parse the response as JSON
    const d = await response.json();
    //console.log(d)
    dataAdd.push(d);
    // Return the parsed data to the caller
    return d;
    
  } catch (error) {
    // Handle any errors that occurred during the fetch or parsing
    console.error("Error fetching data:", error);
    throw error; // Rethrow the error to let the caller handle it
  }
}

```
