## Point

二次元上の点は Point で表現します。

new google.map.Point(**x**:Number, **y**:Number):Point は、 **x** と **y** を元に Point を生成します。

|          |          |
|----------|----------|
| x:Number |          |
| y:Number |          |

```js
let x = 12;
let y = 34;
let p = new google.maps.Point(x, y);

p.equals( new google.maps.Point(x, y) ) // -> true
p.toString()                            // -> "(12,34)"
```


