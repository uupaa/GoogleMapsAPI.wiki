## LatLng

緯度と経度の情報は new google.maps.LatLng(...):LatLng で生成する LatLngObject で表現します。

new google.maps.LatLng() には以下のバリエーションがあります。

1. new google.maps.LatLng(**lat**:Number, **lng**:Number):LatLng
2. new google.maps.LatLng(**latLng**:LatLngLiteralObject):LatLng

|            |              |
|------------|--------------|
| lat:Number | -90 〜 90    |
| lng:Number | -180 〜 +180 |

```js
let lat = 12;
let lng = 34;
const latLngLiteral = { lat: lat, lng: lng }; // LatLngLiteralObject

let ll = new google.maps.LatLng(lat, lng);

ll.lat();           // -> 12
ll.lng();           // -> 34
ll.toJSON();        // -> {"lat":12,"lng":34}
ll.toString();      // -> "(12, 34)"
ll.toUrlValue();    // -> "12,34"

// ll.equals(latLngLiteral);  // -> エラー. LatLngObject に変換してから使用します
ll.equals( new google.maps.LatLng(latLngLiteral) ); // -> true
```

## LatLngLiteral

LatLngLiteralObject は `{ lat:Number, lng:Number }` で構成される Object で、多くの場所で LatLngObject の代わりに使用することができます。

|            |              |
|------------|--------------|
| lat:Number | -90 〜 +90   |
| lng:Number | -180 〜 +180 |

```js
const latLngLiteral = { lat: lat, lng: lng }; // LatLngLiteralObject

let ll = new google.maps.LatLng(latLngLiteral);
```

## LatLngBounds

緯度経度の矩形を示す情報は、LatLngBoundsClass で表現します。

new google.maps.LatLngBounds(**sw**:LatLng|LatLngLiteral, **ne**:LatLng|LatLngLiteral):LatLngBounds は、
**sw** の南西から **ne** の北東の2点の位置情報を元に、矩形情報を格納した LatLngBounds を生成します。

```js
let ll1 = { lat: 12, lng: 34 };
let ll2 = { lat: 0, lng: 0 };
let ll3 = { lat: 1, lng: 2 };
let llb = new google.map.LatLngBounds(ll1, ll2);

llb.contains(ll3)               // -> true. 含んでいれば true
llb.equals(new google.map.LatLngBounds(ll1, ll2)) // -> true. 等しければtrue
llb.extend(LatLng)              // LatLng を含むように矩形を拡張
llb.getCenter()                 // -> LatLng, 中心を計算
llb.getNorthEast()              // -> LatLng, 北東の角を返します
llb.getSouthWest()              // -> LatLng, 南西の角を返します
llb.intersects(LatLngBounds)    // -> Boolean, 引数で与えられた LatLngBounds と交わっている場合にtrue
llb.isEmpty()                   // -> Boolean, 矩形が空なら true
llb.toJSON()                    // -> { "east", "north", "south", "west" }
llb.toSpan()                    // -> ?
llb.toString()                  // -> "(east, north, south, west)"
llb.toUrlValue()                // -> "lat_lo,lng_lo,lat_hi,lng_hi" の何れかを返す
llb.union(LatLngBounds)         // LatLngBounds を含むように矩形を拡張
```

## LatLngBoundsLiteral

google.maps.LatLngBoundsLiteral は { **east**:Number, **north**:Number, **south**:Number, **west**:Number } で構成される Object で、
多くの場所で LatLngBounds の代わりに使用する事ができます。

|              |              |
|--------------|--------------|
| east:Number  | -180 〜 +180 |
| north:Number |  -90 〜 +90  |
| south:Number |  -90 〜 +90  |
| west:Number  | -180 〜 +180 |

```js
let rect = { east:180, north:90, south:90, west:180 };
let llb = new google.maps.LatLngBounds(rect);
```

