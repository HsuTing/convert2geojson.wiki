This is just for creating a simple map. Therefore, if you want to create a complex map, you can see [mapbox api](https://www.mapbox.com/mapbox-gl-js/examples/).

* [Map](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#map) -> doing all function: `Init`, `Add`, `Set` and `Reset`
* [Init](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#init)
* [Add](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#add)
* [Input](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#input)
* [Set](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#set)
* [Reset](https://github.com/HsuTing/convert2geojson/wiki/require-convert2geosjon#reset)

## Example code

* [Not using config.js](https://github.com/HsuTing/convert2geojson/blob/gh-pages/example/src/index1.jsx) -> [Demo](http://hsuting.github.io/convert2geojson/example/index1.html)
* [Using function Map](https://github.com/HsuTing/convert2geojson/blob/gh-pages/example/src/index2.jsx) -> [Demo](http://hsuting.github.io/convert2geojson/example/index2.html)
* [Getting data from a link](https://github.com/HsuTing/convert2geojson/blob/gh-pages/example/src/use-url.jsx) -> [Demo](http://hsuting.github.io/convert2geojson/example/use-url.html)
* [Getting data from a local file](https://github.com/HsuTing/convert2geojson/blob/gh-pages/example/src/use-local-file.jsx) -> [Demo](http://hsuting.github.io/convert2geojson/example/use-local-file.html)

## Map

* Require `convert2geojson.config.js`:
```
var convert2geojson = require('convert2geojson');
var config = require('./convert2geojson.config.js');

(function() {
  convert2geojson.Map(config);
})();
```

* Using an object:
```
var convert2geojson = require('convert2geojson');

(function() {
  convert2geojson.Map({
    output: {
      filename: '[name].geojson',
      path: './output/'
    },
    simple: {
      id: "map",
      center: {
        lat: 23.619, 
        lon: 120.795,
        zoom: 7
      },
      include: [
        {'data': {}}
      ]
    }
  });
})();
```

* If you do not know how to set `convert2geojson.config.js`, seeing [create a simple map](https://github.com/HsuTing/convert2geojson/wiki/create-a-simple-map).

## Init

```
  let map = convert2geojson.Init("map", {
    lat: 23.619, 
    lon: 120.795,
    zoom: 7
  }); 
```
* The first argument is `id` for map.
* The second argument is for setting map, and it is the same with `simple.center` in `convert2geojson.config.js`.

## Add

Using this function to add geojson on the map:
```
  convert2geojson.Add(map, "./example/data/[name].geojson", [
    {'data': {}}
  ]);
```
If your data is not at local, you need to set second argument to be `undefined`, and add data in third argument`s object.
```
  var output = {"type":"Feature","geometry":{"type":"Point","coordinates":[125.6,10.1]},"properties":{"name":"Dinagat Islands"}};
  convert2geojson.Add(map, undefined, [
    {'data': {data: output}}
  ]);
```
* You need to save data from `Init` to a variable, and give this variable to add in the first argument.
* The second argument is the path of your file, and this form is `{your path}/[name].{your file extension}`. You do not change `[name]`. Because program will change `[name]` to `filename`.
* The third is an array, and it is the same with `simple.include` in `convert2geojson.config.js`.
* You can see [here](https://github.com/HsuTing/convert2geojson/wiki/create-a-simple-map#custom-content) to know what you can add in the third argument.

## Input

Using this function to get goejson:
```
  var output = convert2geojson.Input(data, "temp." + type, symbol);
```
* The second argument is `filename`, and `type` is this file`s type. If you need to give many files, you need to change file name.
* `symbol` is identical with `symbol` in [convert2geojson.config.js](https://github.com/HsuTing/convert2geojson/wiki/convert2geojson.config.js).

Adding a function to modify the data before this program converts data to geojson:
```
function handleFunction(d) {
  d[0].data[0].name = "try_1";
  return d;
};
var output = convert2geojson.Input(data, "temp." + type, symbol, handleFunction);
```

## Set

```
  $(".simple-map-set").click(function() { convert2geojson.Set(map); }); 
```

* This is set map to user`s GPS positioning.

## Reset

```
  $(".simple-map-reset").click(function() {
    convert2geojson.Reset(map, {
      lat: 23.619, 
      lon: 120.795,
      zoom: 7
    }); 
  });
```

* You need to save data from `Init` to a variable, and give this variable to add in the first argument.
* Reset map at the place where you set.