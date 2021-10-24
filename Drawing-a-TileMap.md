# Syntax
```
method draw
param  {Number}   camLeft               Left Coordinate.
@param  {Number}   camTop                Top Coordinate.
@param  {Object}   [pg]                  off-screen graphics buffer.
```

# Information

draw() draws a TiledMap.

Visible property is respected.

Opacity is ignored.

The use of a off-screen graphics buffer is optional.

Canvas (or the off-screen graphics buffer) IS NOT CLEARED BEFORE DRAWING.