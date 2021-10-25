# setPositionMode

## Syntax

```
method setPositionMode
param  {String}   mode                 "CANVAS" or "MAP".
```
Position
## Information

Defines the meaning of draw and drawLayer coordinates.

By default, the coordinates are read as pixel position. but with setPositionMode("MAP"), they become Tiles Coordinates.

## Example

```js
var tmap, x, y;

function preload() {
  tmap = loadTiledMap("desert", "data");
}

function setup() {
  createCanvas(800, 600);
  textSize(24);
  x = 0;
  y = 0;
}

function draw() {
  background(128);
  tmap.draw(x, y);
  text("Map Coordinates: " + x + ", " + y, 10, 50);
  text("Position Mode: " + tmap.getPositionMode(), 10, 100);

  if (keyIsPressed) {
    if(key == 'a' || key == 'A') x -= 1;
    if(key == 'd' || key == 'D') x += 1;
    if(key == 'w' || key == 'W') y -= 1;
    if(key == 's' || key == 'S') y += 1;
  }
}

function keyPressed(){
  if(key == 'c' || key == 'C') {
	tmap.setPositionMode("CANVAS");
	x = 0;
	y = 0;
  }
  if(key == 'm' || key == 'M') {
	tmap.setPositionMode("MAP");
	x = 0;
	y = 0;
  }
}
```
# setDrawMode

## Syntax

```
method setDrawMode
param  {Constant} mode                 CORNER or CENTER.
```

## Information

Defines the meaning of draw and drawLayer coordinates.
By default, they are camLeft and camTop - the left/top coordinates of the camera,
but with setDrawMode(CENTER), they become the coordinates of the camera center.

## Example

```js
var tmap, x, y;

function preload() {
  tmap = loadTiledMap("desert", "data");
}

function setup() {
  createCanvas(800, 600);
  textSize(24);
  x = 0;
  y = 0;
}

function draw() {
  background(128);
  tmap.draw(x, y);
  text("Map Coordinates: " + x + ", " + y, 10, 50);
  text("Draw Mode: " + tmap.getDrawMode(), 10, 100);

  if (keyIsPressed) {
    if(key == 'a' || key == 'A') x -= 1;
    if(key == 'd' || key == 'D') x += 1;
    if(key == 'w' || key == 'W') y -= 1;
    if(key == 's' || key == 'S') y += 1;
  }
}

function keyPressed(){
  if(key == 'o' || key == 'O') tmap.setDrawMode(CORNER);
  if(key == 'c' || key == 'C') tmap.setDrawMode(CENTER);
}
```

# getPositionMode

## Syntax

```
method getPositionMode
return {String}   mode                 "CANVAS" or "MAP". Default: "CANVAS".
```

# getDrawMode

## Syntax

```
method getDrawMode
return {Constant} mode                 CORNER or CENTER. Default: CORNER.
```

# getPosition

## Syntax

```
method getPosition
return {p5.Vector}
```

## Information

Depending on dramMode, returns the camera corner or center coordinates.

Depending on positionMode, returns the Map or Canvas coordinates.

Essentially, you get the coordinates of last draw.
