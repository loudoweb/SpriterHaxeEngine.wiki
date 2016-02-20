A Library allows to use Spriter with your game engine.

You have to set a reference to the library your are using in the SpriterEngine or directly in the Spriter (if your are not using SpriterEngine).

There are already some libraries to start using SpriterHaxeEngine for your game made by different contributors. Some of them haven't been pull requested to this repo yet.

Available from this repo: 

Simple bitmap library (bitmaps handled with addChild, dependency : openfl)

| Library               | State         | Note                           | Targets                   | Best for |
| --------------------- |:-------------:| ------------------------------:| -------------------------:|---------:|
| SpriterLibrary        | working       |  Use Bitmaps with addchild     | openfl | flash |
| BitmapLibrary         | working      |   Use only one Bitmap with copypixels() | openfl | flash |
| TilelayerLibrary      | working      |    Use haxelib Tilelayer (drawTile()) | openfl | cpp, html5