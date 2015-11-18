# convert2geojson.config.js

## Basic

```
module.exports = { 
  input: [
    {'try': {
      url: './input/test.json',
      symbol: {lon: 'Longitude', lat: 'Latitude', unit: { Village: "Village" }}
    }}  
  ],  
  output: {
    filename: '[name].json',
    path: './output/'
  }   
}
```
1. In input, first key name is output filename. In this example, try is output filename. `url` can be **a path of file or a link**. `lon` is name of Longitude. `lat` is name of Latitude. For example, if your file is like `{Longitude: 120, Latitude: 24}`, you need to set `{lon: 'Longitude', lat: 'Latitude'}`.
2. The most important thing is `unit`. You need to tell program your min unity. `unit` is min unit of every data, and other data will be added in min `unit`. Normal state, you just set every top field `key` in `unit`. Other setting can be seen at [unit](https://github.com/HsuTing/convert2geojson/wiki/Unit).
3. `[name]` in filename is fixed. Do not modify it, but file extension can change to every type you want. `path` is output folder, every file will be created in here.

## Choose output field

```
...
  {'try': {
    url: './input/test.json',
    symbol: {lon: 'Longitude', lat: 'Latitude', include: { Village: "vill" }, unit: { Village: "Village" }}
  }} 
...
```
Write those fields which you want in `include`. In this example, Village is field in input filename, and vill is field in output filename. Therefore, if your json is like `{Village: 10}`, you will get output like `{vill: 10}`.

## Open a simple map

```
module.exports = {
  input: [...],
  output: {},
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
  input: [...],
  output: {},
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
    include: [...]
  }
}
```
`zoom.normal` is for starting and reseting. It is default at **8**. `zoom.min` and `zoom.max` is min and max number. `min` is default at **1**, and `max` is default at **17**. Every number in `zoom` must be in **1 ~ 17**, and `normal` must be between `min` and `max`. 

## Choose output fields
```
module.exports = {
  input: [...],
  output: {},
  simple: {
    ...
    include: [
      {'try': {title: {County: "", Date: "time"}, content: {Village: "village"}}}
    ]
  }
}
```
If you want to add all information in popup content, you just need to empty it, like `{'try': {}}`. `title` will be in popup content at starting. The format in `title` and `content` is same. If value is empty, that will show only value. For example, if your data is like `{"Country": "Taiwan"}`, you can set `{Country: ""}`, and will get `Taiwan` in output. On the other hand, you set `{Country: "Country"}`, and will get `Country: Taiwan`.

![Choose output field](https://lh3.googleusercontent.com/7Wi7Yk9l_Q2Q6zukikTAi9ZXyXH7BtFVSZWvSGLTppT5VO23iA58mF4WD_8y89qW9vYNUUkug6COFXTdVRX7P00BvlVMiLnzg7y9iJQaL55LpuIi6nbTwqrNWCKpUETWUu-IWLxiv_Sovg1_Tw9qA2gy39djvXn8ziFK21DGPs4DKqo9KWSmN5UOMyyKcIfd7D4JlGGE_j_2JcSfsUMIn4PONhwtzCpNDNVtXFflK3LXJ0UFW8qthbTxgrU3h0W4WkHRThXfKVd9E7MItRtUrieE4HMTnCphs5h-36EwRfPp4h-Wf1MsYf3XlEaEfSSQjselivAGAXFwAlqAqO03knTgKxSLBWdYpt2J_ChRfskMXb27r90mFE41337QN_mPlXOTWr4rCEk-Cl28-OoDCH_VFjjBbsrPcGIAZjRGYY7ncl0bggkg0uhSLyznwj9TMN-gckrUqTVKPfc3qpivU2AYl46m1qt4hCsrtX2PXcoZa6yrrqRixJAZoZfM3srpfTHgjeMjojSUatbPurjZUFNtJ-0eAhtM6v4V5QlYf24=w522-h414-no)