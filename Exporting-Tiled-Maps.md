# Exporting a map

To prepare a [Tiled](https://www.mapeditor.org/) map for use by p5.tiledmap you must:

* Go to Tilesets Tab and "Embed Tileset". External Tilesets are not supported, so all data must be on tmx file.
* At Map Properties, change Tile Layer Format to "CSV".
* Go to File -> Export As... and choose "JavaScript map files (*.js)".

When opening javascript file, look for ".tsx" files. Those are external tilesets not embedded.

You can change the relative path of image files. `"image":"tmw_desert_spacing.png",` points to a file on the same folder of JavaScript map file. `"image":"img/tmw_desert_spacing.png",` point to a subdirectory.