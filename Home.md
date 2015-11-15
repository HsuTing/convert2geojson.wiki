# Convert to geojson

**convert2geojson** is use to convert file to `geojson`. Now, it can convert `json`, other types of file will be included soon. Of course, you must have _Longitude_ and _Latitude_ in file.

* json -> Every form is acceptable. But same field name may let you face some problems.

## convert2geojson.config.js

* Basic

```
module.exports = { 
  input: [
    {'try': {
      url: './input/test.json',
      symbol: {lon: 'Longitude', lat: 'Latitude'}
    }}  
  ],  
  output: {
    filename: '[name].json',
    path: './output/'
  }   
}
```
In input, first key name is output filename. In this example, try is output filename. `url` can be a path of file or a link. `lon` is name of Longitude. `lat` is name of Latitude. `[name]` in filename is fixed. Do not modify it, but file extension can change to every type you want. `path` is output folder, every file will be created in here.

* Choose output field

```
...
  {'try': {
    url: './input/test.json',
    symbol: {lon: 'Longitude', lat: 'Latitude', include: { Village: "vill" }}
  }} 
...
```
Write those fields which you want in `include`. In this example, Village is field in input filename, and vill is field in output filename. Therefore, if your json is like `{Village: 10}`, you will get output like `{vill: 10}`.