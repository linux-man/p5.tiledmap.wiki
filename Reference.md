# Objects

### TileMaps

All Maps properties are accessible (and editable) through the TileMaps object.

```js
console.log(TileMaps)
```

> Object { desert: {…}, hexagonal: {…}, isometric: {…} }

```js
console.log(TileMaps["desert"])
```

> Object { compressionlevel: -1, height: 40, infinite: false, layers: (1) […], nextlayerid: 2, nextobjectid: 1, orientation: "orthogonal", renderorder: "right-down", tiledversion: "1.7.2", tileheight: 32, … }

```js
console.log(TileMaps["desert"].layers.length)
```

> 1

```js
console.log(TileMaps["desert"].layers[0])
```
> Object { data: (1600) […], height: 40, id: 1, name: "Ground", opacity: 1, type: "tilelayer", visible: true, width: 40, x: 0, y: 0 }

# Methods

### loadTiledMap

```
param  {String}   mapName               Map name.
param  {String}   [imagePath]           Path to the image file(s). Default: "/".
param  {Number}   [transparentOffset]   Maximum difference on RGB channels to apply Tile transparency. Default: 4.
param  {Function} [callback]            Name of a function to call once map loads.

return {p5.TiledMap}
```

```js
function preload() {
  tmap = loadTiledMap("desert", "data");
}
```

## Draw Methods

## draw

draw() draws a TiledMap.

* Layer Visible property is respected.
* Opacity is ignored.
* The use of a off-screen graphics buffer is optional.
* Canvas (or the off-screen graphics buffer) IS NOT CLEARED BEFORE.

```
param  {Number}   camLeft               Left Coordinate.
param  {Number}   camTop                Top Coordinate.
param  {Object}   [pg]                  Off-screen graphics buffer.
```

```js
function draw() {
  background(128);
  tmap.draw(0, 0);
}
```

### drawLayer

drawLayer() draws a TiledMap Layer.

* Visible property is ignored when drawing individual layers.
* The use of a off-screen graphics buffer is optional. Can be used for extra image editing or if you want to use the layer opacity property (which is ignored when drawing to canvas).
* Canvas (or the off-screen graphics buffer) IS NOT CLEARED BEFORE (that's up to you).
* That means you can draw several layers on a buffer, but the layer opacity will affect all layers drawn before.

```
param  {Number}   layer                 Layer Index.
param  {Number}   camLeft               Left Coordinate.
param  {Number}   camTop                Top Coordinate.
param  {Object}   [pg]                  Off-screen graphics buffer.
```

```js
function draw() {
  tmap.drawLayer(0, 0, 0);
}
```
