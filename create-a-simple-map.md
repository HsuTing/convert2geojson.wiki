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

## Choose output fields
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

![Choose output field](https://lh3.googleusercontent.com/GWAA4JvJjT6pO-TKCr-EYN8HTMeHdfIoVYok-RYSH54IGRaVDSeDK42SdNvZCIFKWIDhi9Eaf3m6I9MrQo3IfTcf2Aly-5T_xRUlSxSjNuptxZGyDh2P9vhDRmWZvT3ofc2a5xUnwboNFrb713W38J8DuVcJXBoFl09DUNHcc9BNAyP6HmKulaHuSXmunHyBrm1_Lkk2KSWJeW0G24LwzPq7AHvio2rc0AyHtgP5WpG7naKuqJ8hADVds8dfjVpi3hx36kuQgZdYuHEVaCB8-CsfU499H_lig6v7F1eWJkISXLXvd6zBDk12TT-X18cOAhAXXY_-EBbL7JoUj33ZuBwnmYwSBhDOs8eIGs55G5NWIknGxjwAvH0T7r99JIKUAXVt1z2s046KVelMFLSZDviL6_Tvb6UfqJPSv2wB4egKFc11ifXseJwQN5vh_CpNE_ctgRDNisgxkANBFXP29RRtz2TIWuIDTqabhawJ_5gMb24yLXEp2F5ieQkYACML2VfaO3N4JqbHf0NWd1XA5XeVbrBQoIoKzpqdXXaWlgk=w1472-h856-no)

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