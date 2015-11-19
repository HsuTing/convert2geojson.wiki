# convert2geojson.config.js

## Basic

```
module.exports = { 
  input: [
    {'try': {
      url: './input/test.json',
      symbol: {lon: 'Longitude', lat: 'Latitude', unit: { Village: "Village" }}
    }}  
  ],  
  output: {
    filename: '[name].json',
    path: './output/'
  }   
}
```
1. In input, first key name is output filename. In this example, try is output filename. `url` can be **a path of file or a link**. `lon` is name of Longitude. `lat` is name of Latitude. For example, if your file is like `{Longitude: 120, Latitude: 24}`, you need to set `{lon: 'Longitude', lat: 'Latitude'}`.
2. The most important thing is `unit`. You need to tell program your min unity. `unit` is min unit of every data, and other data will be added in min `unit`. Normal state, you just set every top field `key` in `unit`. Other setting can be seen at [unit](https://github.com/HsuTing/convert2geojson/wiki/Unit).
3. `[name]` in filename is fixed. Do not modify it, but file extension can change to every type you want. `path` is output folder, every file will be created in here.

## Add LineString and Polygon in output field

```
...
  {'try': {
    url: './input/test.json',
    symbol: {lon: 'Longitude', lat: 'Latitude', path: 'pathname', unit: { Village: "Village" }}
  }} 
...
```
`pathname` is `key` in data. For example, if your data is like `{'line': [ [10, 20], [20, 30] ]}`, you need to set `{path: 'line'}`.

## Choose output field

```
...
  {'try': {
    url: './input/test.json',
    symbol: {lon: 'Longitude', lat: 'Latitude', include: { Village: "vill" }, unit: { Village: "Village" }}
  }} 
...
```
Write those fields which you want in `include`. In this example, Village is field in input filename, and vill is field in output filename. Therefore, if your json is like `{Village: 10}`, you will get output like `{vill: 10}`.