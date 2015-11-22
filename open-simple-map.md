# Open simple map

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
If you just open a simple map, `id` is not important. You can set every name which you want. Add your filename in `include`, but file must in the folder of `output.path`. `center` is for map center.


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
      zoom: {
        normal: 8, 
        min: 1,
        max: 17
      }   
    },  
    include: [
      {'try': {}} 
    ]
  }
}
```
`zoom.normal` is for starting and reseting. It is default at **8**. `zoom.min` and `zoom.max` is min and max number. `min` is default at **1**, and `max` is default at **17**. Every number in `zoom` must be in **1 ~ 17**, and `normal` must be between `min` and `max`. 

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
If you want to add all information in popup content, you just need to empty it, like `{'try': {}}`. `title` will be in popup content at starting. The format in `title` and `content` is same. If value is empty, that will show only value. For example, if your data is like `{"Country": "Taiwan"}`, you can set `{Country: ""}`, and will get `Taiwan` in output. On the other hand, you set `{Country: "Country"}`, and will get `Country: Taiwan`.

![Choose output field](https://lh3.googleusercontent.com/ilFmXDDZ_DkpXGSWe7v5ZEzo6EYe7yANoXFWEolTK9p5S3cgl0Jq9meT6ftE_gCVecms2M2HJgT6TJBYa8iqw70qm83oo_aJxas3bN_6VAuVrOhloyiD9vkdItpiQoVP9HcDLgNXBqXXLk8LZS9lhTKFfSAVtOosvhFqnSiLf1f4pWDCJZZQxjFGvIAZ84wN39xZ45LF94WJ-y16oJxacM-U9jDuf1rTV84oilpHgCWy8trNwgjT1Mrec3QGBqef3gXeAbZQMKje-vfPRrWj_8IJSxf8ZqmXtZSs-dYyorTvl0BncXFFmulG7ZxphmOLg6JvLQqkQHDGsiNFRcam6h1YiCibpI1S68XQA7Y7LuQRZSMg2mP1vTXHm8eGea9YY2VvmVb-A_gyAfDeEfROEtJ1ZoHsR9Afnv-iW_iDRj55aSpD7uj-tb5eQyCupZr7LRoSH57BkhMNf8LQpiYcrhM147meFnMHTIZAPsAWN9bB2Tt7uorl3KXf7MDEWyFF5sSRvD2nQmxDIp7SXAmZI2ftpw7SzYcYiK9fw6lYLGY=w522-h414-no)

## Custom point icons

```
function pointFunction(info, point) {
  return L.circle(point, 500, {
    color: 'red',
    fillColor: '#f03',
    fillOpacity: 0.5 
  }); 
};

module.exports = {
  output: {...},
  simple: {
    ...
    include: [
      {'try': {point: pointFunction}}
    ]
  }
}
```

You can make your custom point icons. You just need to add a function to `simple.include.{filename}.point`. In function, argument `info` is all information in your point, and `point` is your coordinates. So, you can set a function to change icon when a number of data is exceed a level. It is like this.
```
function pointFunction(info, point) {
  if(info.year == 2015) {
    return L.circle(point, 500, {
      color: 'red',
      fillColor: '#f03',
      fillOpacity: 0.5
    });
  }
};
```
If you do not return a icon, it will set point to a default icon. If you have problem about setting custom point icons, you can see [leaflet documentation](http://leafletjs.com/reference.html).

## Filter data

```
function filterFunction(info) {
  if(info.year == 2015) {
    return true;
  }
}
module.exports = {
  output: {...},
  simple: {
    ...
    include: [
      {'try': {filter: filterFunction}}
    ]
  }
}
```
You can filter your data. You need to add a data in `simple.include.{filename}.filter`. In function, argument `info` is all information in your data. If you do not return a value, it is ok.