# Convert to geojson

**convert2geojson** is use to convert file to `geojson`. Now, it can convert `json`, other types of file will be included soon. Of course, you must have **_Longitude_** and **_Latitude_** in file.

## json 

* Every form is acceptable, but data must have a min unity.
* Same field name will be collect in array.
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

## Command

- `-ncv` -> not convert data to geojson
- `-test` -> open simple map

## Simple map

- Simple map will be at `http://localhost:9090/`.
- Simple map server use [webpack dev server API](https://webpack.github.io/docs/webpack-dev-server.html).

![Simple Map](https://lh3.googleusercontent.com/bNlpprMub0CIMeReeDURKuSZhwEne4LMkDfe2eNI2U-w567ssnqgU-jWuIPRw--CnbX8PaIknowTNq2ouJrRZsCz8F55SnEeuTqff5WWSPu5WrzotLT-Oxx5WPLdhVxt1Sxt3F8l0tdYKP4i2chgHRLzTR--W1_kODfya-XANa7JGuJgZVh40SystLma_URYIhAoMNHyogbhi5nXN7VBxyrAvHC2gQQV7-RmAH7P0mL0-e9o80ISyIdwTLRr_WnaOARMtEXUkSAWdIQrLkW3_rVIYkUN6JoE0Kkn0bs7H7at7Cv9WreqaB1EFKwfathAe19thYH4lRxpxcI3cG91IKoXIbDW1ZRrgoacw48wk0oR8H04PVbTuflfBUGuNsbPfLBdrgwc7QXwpx0dakysrHE3EPqAMFs1_CkFe-NDx_QXQR_OM8alfb4fl8H7E5Jd7GvBN-bXs_xZD2wZT8_L-VGR3u7QqW395x5FHZ-7HxWTkhRSoXHyAQcLOndd6iug-Pp2aYm3ICYsDn4mnkzbikb_cg4TpuvhIsLZS6eebQg=w2538-h1272-no)