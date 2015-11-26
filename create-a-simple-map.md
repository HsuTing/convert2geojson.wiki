## Basic
```
module.exports = {
  output: {
    filename: '[name].geojson',
    path: './output/'
  },
  simple: {
    id: "map",
    center: {
      lat: 23.619, 
      lon: 120.795
    },  
    include: [
      {'try': {}} 
    ]
  }
}
```
If you just need to create a simple map, `id` is not important. You can set every name which you want. Add your filename in `include`, but file must in the folder of `output.path`. `center` is for map center.


## Setting the level of scaling

```
module.exports = {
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
      {'try': {}} 
    ]
  }
}
```
`simple.zoom` is default at **7**. 

## Custom content
```
module.exports = {
  output: {...},
  simple: {
    ...
    include: [
      {'try': {title: {County: "", Date: "time"}, content: {Village: "village"}}}
    ]
  }
}
```
If you write `{'try': {}}`, all information will show on the simple map. `title` will be in popup content at starting. The format in `title` and `content` is same. If value is empty, that will show only value. For example, if your data is like `{"Country": "Taiwan"}`, you can set `{Country: ""}`, and will get `Taiwan` in output. On the other hand, you set `{Country: "Country"}`, and will get `Country: Taiwan`.

![Choose output field](https://lh3.googleusercontent.com/Xnkep5HyuJ-X85WUa6xowvS8X8yv9uP0pMwIKAd76tjpE9KJzrsDY5Qd1gVxDTJ7g5hVV3GBUPH_jvaRCLYrKaIQNxCDFiqqeWbgr0iT8BTH1UMmBQzctZa22itHN6YtWM3WOHKZWC-S7JPIei-Sb6FDxPFlkWyFsUX484JYIc_A6IFFGecaZ62dpQ64mu2Oa4aBukRBAVp-2OPvXr537fpKMA1BTdeuSHh4VlPzy4qWIc1X-SxjkXV2jDdWBj-FoIKh3VPUD35stT-Q1t5IvEBQdYvuONtGn7I8Z4cHlvvW6Hxwxd1-9Rvqq6HQ5OR5rHeRMcYLARmHCEQONVDJqKg0o1ViKXN9wtmo9t3Z5FshTDxURgWAja5uTpVpvN-Zv1JvrBk3wILBmzldk6SYiOt2reNU28xC1UBs08XNCwOrGaxt2238Fn_7iNSisCdUDejWgTf6_9jkRwXcg9j3XK2CI1mnTrJwpktK9m8YquVtysuylxTuJ1m6EgilWsdVKBmee2Ai9LlDRIkdpvGVl8rDMqK9GcNNW_oRc-Davrw=w2556-h1262-no)

## Custom layer

```
var style = { 
  polygon: {
     visible: true,
     style: {
       "fill-color": "blue",
       "fill-opacity": 0.5 
     },  
     info: true,
     filter: [ "all" ]
   },  
   line: {
     visible: true,
     style: {
       "line-color": "blue",
       "line-width": 8
     },  
     info: true,
     filter: [ "all" ]
   },  
   circle: {
     visible: false,
     style: {
       "circle-radius": 10, 
       "circle-color": "blue",
       "circle-blur": 1
     },  
     info: true,
     filter: [ "all" ]
   },  
   icon: {
     visible: true,
     style: {
       "icon-image": "marker-15"
     },  
     info: true,
     filter: [ "all" ]
   }
};
module.exports = {
  output: {...},
  simple: {
    ...
    include: [
      {'try': {style: style}}
    ]
  }
}
```

* `visible` -> show this layer on the map.
* `info` -> show information when users click this layer.
* `filter` -> filter data which should be included on the map. You can see the bottom of [this website](https://www.mapbox.com/mapbox-gl-style-spec/#filter).
* `style` -> set layer`s style.
  * `polygon.style` is identical with [fill.paint](https://www.mapbox.com/mapbox-gl-style-spec/#fill).
  * `line.style` is identical with [line.paint](https://www.mapbox.com/mapbox-gl-style-spec/#line).
  * `circle.style` is identical with [circle.paint](https://www.mapbox.com/mapbox-gl-style-spec/#circle).
  * `icon.style` is identical with [symbol.layout](https://www.mapbox.com/mapbox-gl-style-spec/#symbol).
* Wanting to change `icon-image`, you can see [here](https://www.mapbox.com/maki/).
* This is not needed to write complete `style`. You just write those layer whose style you want to change.
* In this example, `style` is the default in this program. Therefore, you can reference it to change layer`s style.