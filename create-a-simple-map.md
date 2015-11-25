# Create a simple map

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
If you want to add all information in popup content, you just need to empty it, like `{'try': {}}`. `title` will be in popup content at starting. The format in `title` and `content` is same. If value is empty, that will show only value. For example, if your data is like `{"Country": "Taiwan"}`, you can set `{Country: ""}`, and will get `Taiwan` in output. On the other hand, you set `{Country: "Country"}`, and will get `Country: Taiwan`.

![Choose output field](https://lh3.googleusercontent.com/1QeWa7bl-FYf27W3EzMWFH4GQ1yLQtq1OpOh2N7AM0t-BZvhIAIn6Sj5c3ba57IEhYUTCvNLzkZ7bewMMCEWQls-2MOe6aZy5Y5zOTE06NLdLMxsdXuubAOO4VlR8MwB_AE6BEXBaOsiSfB0B9oYaWkGi6sF8bA43g4YWEa5Y0bS8FomT2ATvsxOVRQ_vghrbaeKoYCpbLTHvh32WXgz3Q4305Yek--lisLj5kB-ov5aggEyobdY8crr5RUtLdWvOqjElV9megHn2OfHCganfQ4_DZtefOY67IzONzKKHW5poj_BFsvU6hbOyx-YokoScBVVgvJGeoURmoY3HI-QJpd2DlqDNvVUfTy9lZ8JnWjCfAVXTESkamInq0hUtLKhFfad_hc_Q0nc4xR2QyJc8qdqWElDOgeJK6SQM9LM7pAjkY1HUIa9gC07dfiymBNQlR8WSqXArZ3gTprVCO4Rpio6OXufCJTRg1DMU5u_4WTTk6US7Pl8F0TNi0YZb0H-tb-oxi1vorZQ-a0RLGG9luAFvuwd3T6BpQFtBJmeV0g=w522-h414-no)