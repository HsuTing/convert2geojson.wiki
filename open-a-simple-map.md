# Open a simple map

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
    include: [...]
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

![Choose output field](https://lh3.googleusercontent.com/bZxliaVHeU3m8lBt_Vjbx7Fw0dIGfBEDgnxSHXww7qEKck2mgjBvFEdpRR9bpJ1P014CLrOofxi0JkSY3I2Fojvk-X8yeJnbExJJMwwZfmV7wpBcXvbyNM8v4jYtTlpu2KDVCpAzLI6zdt88pfuUwMSSBs3MNDy4EmuEeZG5VpPH2WC3Qu3Nzg34W_fEG_8PmeBXX4-FgycLBPZh4tzgkUEMlWVnSDgCYTBookEhLErxabTXdZ5DHbEt94ACFqxyBJrE2QV8wQ_jmmp2DZb0xgD-C6A5KskCuHCOIPA6sA0vyWSCXtyb0SDNpWvvDt5rBdb1FGIQGXeH147aE9IKDxMwDTOUp98dWD6VVIsOGH89CsD8lw4ZtZMSr20onPxd-8flSg8OD9Iu4dh7uSxIQoIWd4U9bpqGQmJ_vbgXVHkWSjVv8sEkzOfWOl5WSOb4TpjZ5Gm5EkBDb2DGZlkKgDb0GjMOnJtaRBoQe1KJJmm_tvFC4yiWEHMEIzteXOhX1hnmg_rY0QHAVZac6b7vOhHlVxatnY9OBQe8Dax_mJs=w522-h414-no)