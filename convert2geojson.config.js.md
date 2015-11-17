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

![Choose output field](https://lh3.googleusercontent.com/reTXRXbeN074iqw2ALSAfkndxzIBWReI_iWYDBiYaUZQQXuaxfL3qaE3oVI-fu1Q0N7LFlPAEuWjxSQ5dOIqTi3trbFMHXAxgD4fEqb1oYBT-UV4GMHdY4ElPtfD37LRjgey7gXl-wvjone8Z2neO3SuM_iT1vn8gohxS7EWZZHWTTpayTkuhhSrE8WCEjql-DNq0vPrAl-TV1PSc_vEWlqnG3ACEhMYJ6Q7cnWxdYrP6dM7c71jd-R9YHannCSbk5AegMdcv_splzKsgP3tM43uQKobqj-ktCc4LN4zCdShwUXDwUheyp7f_RXLHjJGMCJ0foGHOFUb7QUySdebiACYCTgfhUz3VGZHNou_tuuhjcyvLjBWY-ob2AfQ57WKGqNa7SlJMm5DqcpnRO_on1k0I4Vx-cIM_Wjw2DH9frwfbza9dce27vAvY9msQU-Z1njNzSslB5X1dnRqN5z8pD6kGxX4eQGGTlB3xiC7oc1cj9tJk_1lHoPZkJSMArI5WbKsjvKf3la4V9hSw-yRCxYfCDpt0Me09qjHDz9jlv0=w522-h414-no)