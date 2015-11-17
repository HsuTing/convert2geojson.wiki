# Convert to geojson

**convert2geojson** is use to convert file to `geojson`. Now, it can convert `json`, other types of file will be included soon. Of course, you must have **_Longitude_** and **_Latitude_** in file.

## json 

* Every form is acceptable, but data must be in a array.
* Same field name may let you face some problems.
* Example:
```
[
  {...},
  {...},
  {...}
]
```

## Command

- `-ncv` -> not convert data to geojson
- `-test` -> open simple map

## Simple map

- Simple map will be at `http://localhost:9090/`.
- Simple map server use [webpack dev server API](https://webpack.github.io/docs/webpack-dev-server.html).

![Simple map](https://goo.gl/photos/324yEHLSyzVBPyPcA)