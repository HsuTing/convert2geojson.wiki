# unit

`unit` is a difficult argument. As a result, I open a new page to Explain this. For example, I have a input file like this.
```
[
  {
    "num": "0",
    "text": {
      "name": "title", 
      "num": {
        "no": "0",
        "test": "1"
      }
    }
  }
]
```

If you set `unit: { num: {} }`, The program will find this to be a unit.
```
"num": {
  "no": "0",
  "test": "1"
}
```

If you set `unit: { num: "" }`, The program will find this to be a unit.
```
{
  "num": "0",
  "text": {
    "name": "title", 
    "num": {
      "no": "0",
      "test": "1"
    }
  }
}
```

* Program will find the form which is same as unit from top to bottom. and other data will be added to unit final. Other data in same level will be included in `unit`.
* `unit` is for same complex data, so do not be worry about this. You just set one field `key` on the top level in `unit`.

## When you need to set special unit

If your input data like this
```
{
  "year": "2015",
  "data": [
    {
      "name": "Taipei",
      "Lat": 25,
      "Lon": 121
    },
    {
      "name": "Tokyo",
      "Lat": 35,
      "Lon": 139
    }
  ]
}
```

You just set `unit` to `{name: ""}`, and `year` will be added in all field in `data`. It is like this.
```
"data": [
  {
    "name": "Taipei",
    "Lat": 25,
    "Lon": 121,
    "year": "2015"
  },
  {
    "name": "Tokyo",
    "Lat": 35,
    "Lon": 139,
    "year": "2015"
  }
]
```

Then, your output file will be like this.
```
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          121,
          25
        ]
      },
      "properties": {
        "year": "2015",
        "name": "Taipei",
        "lon": 121,
        "lat": 25
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          139,
          35
        ]
      },
      "properties": {
        "year": "2015",
        "name": "Tokyo",
        "lon": 139,
        "lat": 35
      }
    }
  ]
}
```