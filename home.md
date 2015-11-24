# Convert to geojson

**convert2geojson** is used to convert files into `geojson` format, and can open a simple map to show all data.

## Command

- `-ncv` -> (does) not convert data to geojson
- `-test` -> open simple map

## Simple map

- The map can be accessed at `http://localhost:9090/`.
- The map server uses [webpack dev server API](https://webpack.github.io/docs/webpack-dev-server.html).

![Simple Map](https://lh3.googleusercontent.com/bNlpprMub0CIMeReeDURKuSZhwEne4LMkDfe2eNI2U-w567ssnqgU-jWuIPRw--CnbX8PaIknowTNq2ouJrRZsCz8F55SnEeuTqff5WWSPu5WrzotLT-Oxx5WPLdhVxt1Sxt3F8l0tdYKP4i2chgHRLzTR--W1_kODfya-XANa7JGuJgZVh40SystLma_URYIhAoMNHyogbhi5nXN7VBxyrAvHC2gQQV7-RmAH7P0mL0-e9o80ISyIdwTLRr_WnaOARMtEXUkSAWdIQrLkW3_rVIYkUN6JoE0Kkn0bs7H7at7Cv9WreqaB1EFKwfathAe19thYH4lRxpxcI3cG91IKoXIbDW1ZRrgoacw48wk0oR8H04PVbTuflfBUGuNsbPfLBdrgwc7QXwpx0dakysrHE3EPqAMFs1_CkFe-NDx_QXQR_OM8alfb4fl8H7E5Jd7GvBN-bXs_xZD2wZT8_L-VGR3u7QqW395x5FHZ-7HxWTkhRSoXHyAQcLOndd6iug-Pp2aYm3ICYsDn4mnkzbikb_cg4TpuvhIsLZS6eebQg=w2538-h1272-no)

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