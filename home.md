# Convert to geojson

**convert2geojson** is used to convert files into `geojson` format, and can open a simple map to show all data.

## Command

- `-ncv` -> (does) not convert data to geojson
- `-test` -> open simple map

## Simple map

- The map can be accessed at `http://localhost:9090/`.
- The map server uses [webpack dev server API](https://webpack.github.io/docs/webpack-dev-server.html).

![Simple Map](https://lh3.googleusercontent.com/oL5_B8R_SPFPOtTHm4z_bX09rHaflhKcEvtAucL8rokwYsPb54-B-mkg7Df34thEWNzHsPeSxAFNhSq9pabRXa9wCk8rwQ6llIngTgry9eFTbIvqUWumlG0Hwqqek_dJASgq140IhdSYKTNX9mdrhkbD3L5VRIUGglBrpkOruOJgDf1Z4omfz3PkQDFG4Htjr-8k4tZtapeKEhl6f8GaysltZ7MK2h6mP6hlTGKZqwRkKK0jMANJiNZP3XCVrQcRPjpU6NI-fa9-xJi7MGa_SIdQYXrA3UREGbOgkfMM5epZIWO6cZHpGRbx4tkjgmChXhoaEG1QxZ_489lw6gjOTSdt4XtB47JcV-Sji11PL7CM2_nZ0u9MoH4eLL3GORE3U3Q72Z_iW46Vuwn2FGBk5OJmiIiBvlkZV3tL5sutK2jbKoXPjiY29MojNgFgozL-O771JMNCSumpbHouEDuR5ei52S3vpTPLvdPdXVX-j4lml6Eofh6V0C-CfY1bg1H3Yd4T0xP-HAqmA9k1IVj871GbxNIjGk2wrZsx-u1dRH4=w2556-h1262-no)

## json 

* Every format is acceptable, but data must have a min unit.
* Identical field names will be collected in an array.
* Data examples:

1. Point
   * It can be a number or an array, such as `20` or `[10, 20, 30]`.
   * If using an array, the number of `Longitude` values must be equal to the number of `Latitude` values.
2. LineString
   * It can be an array, such as `[ [10, 20], [20, 30] ]`.
3. Polygon
   * It can be an array, such as `[ [[10, 20], [20, 30]], [[24, 53], [23, 54]] ]`.

* Example:

Input
```
[
  {
    "name": "title",
    "data": {
      "Lon": "120",
      "Lat": "24",
      "num": "test",
      "test": {
        "num": "0",
        "try": "1",
        "array": [
          {"num": "24"}
        ]   
      }   
    }   
  },  
  {
    "name": "title2",
    "data": {
      "Lon": "120.2",
      "Lat": "24.1",
      "num": "test",
      "test": {
        "num": "2",
        "try": "5",
        "array": [
          {"num": "10"},
          {"num": "2"}
        ]   
      }   
    }   
  }
]
```

Output
```
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          120,
          24
        ]
      },
      "properties": {
        "name": "title",
        "num": [
          "test",
          "0",
          "24"
        ],
        "try": "1",
        "lon": "120",
        "lat": "24"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          120.2,
          24.1
        ]
      },
      "properties": {
        "name": "title2",
        "num": [
          "test",
          "2",
          "10",
          "2"
        ],
        "try": "5",
        "lon": "120.2",
        "lat": "24.1"
      }
    }
  ]
}
```

## csv

* `csv` convert to `Point` only.

Input
```
Date,Lat,Lon,Value
10/15,21,20,100
10/25,12,34,50
10/25,14,52,83
```

Output
```
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          20,
          21
        ]
      },
      "properties": {
        "Date": "10/15",
        "Lat": "21",
        "Lon": "20",
        "Value": "100"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          34,
          12
        ]
      },
      "properties": {
        "Date": "10/25",
        "Lat": "12",
        "Lon": "34",
        "Value": "50"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          52,
          14
        ]
      },
      "properties": {
        "Date": "10/25",
        "Lat": "14",
        "Lon": "52",
        "Value": "83"
      }
    }
  ]
}
```