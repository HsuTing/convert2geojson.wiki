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

![Choose output field](https://lh3.googleusercontent.com/Q3e--DViaqP8wJSpl5EWEeWSz02SIxFYXBFyMODaVB9miPdhc4Kx3jQKdih-GdUEbNIekQZwOFkoqouaiSEdGrmfHnT7EzixXKnxygJgw0_T5zvBpkuldRc1UUDHT1nr9cJieEDtGdBKOQzLzxf6lugfCFp0fFmSeX98XYE3-4K0-Q9jsdIJXA1LbY9L7JzR37xw828lLVx9kdVEQKAhHpOnO2bZc2Sqko29YSfFf28HxHyK1zfAcRPpWBbEOa3aBNXVQu40BLMKsFzMxhasmIi-fZcY9XyZhy24Zso9Na_U_08JnFo3Hm_O20MqzHPhSOGjimMX8CIR6UVT7FXV_ITr6bn7d1Q6c_W8HgQ91b5EMiUpc7K0q9cgR_YfpvOKBg7hJTRhtTMAX2uoLZzAFyGg0sy_GSFBaXbhFb7gwvbQU_ic270znrSSNxEhu5vnxr3MRqLXmF0x3JuEcnXE2Svx2YX5DxZft_6BKg_Tux4h6Uy2kyYSFThlm6KgD7j1UAH5vNoVNUqcVI9hsdZt-s8V5xv9ew4y6EsZc-3GeTk=w1472-h856-no)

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