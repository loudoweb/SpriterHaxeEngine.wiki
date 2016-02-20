A Library allows to use Spriter with your game engine.

You have to set a reference to the library your are using in the SpriterEngine or directly in the Spriter (if your are not using SpriterEngine).

There are already some libraries to start using SpriterHaxeEngine for your game made by different contributors. Some of them haven't been pull requested to this repo yet.

Available from this repo: 


| Library          | State      | Note                           | Targets                   | Best for | Performance |
| ----------------:|:----------:| ------------------------------:| -------------------------:|---------:|------------:|
| SpriterLibrary   | working    |  Use Bitmaps with addchild     | openfl | flash | many Bitmap allocations
| BitmapLibrary    | working    |   Use only one Bitmap with copypixels() | openfl | flash | some BitmapData allocations when no rotation and no scale
| TilelayerLibrary | working    |    Use haxelib Tilelayer (drawTile()) | openfl | cpp, html5, mobile | many TileSprite allocations
| DrawTileLibrary  | working    |    Allow using more than one Tilesheet | openfl (no flash fallback) | cpp, html5, mobile | one DrawList allocation per drawCall, and then use a pool.
| FlixelLibrary    | working    |  flixel 4.0                     | openfl | flixel :) | FlxSprite allocation for each image but reuse them with a cache. This cache should be used to improve non optimized libraries like SpriterLibrary and TilelayerLibrary.
| HeapsLibrary     | didn't test|  [h3d custom library](https://github.com/delahee/h3d/tree/master/samples/spriter_bmp) by delahee                   | h3d | h3d:) | many h2d.Bitmap allocations. Use a cache for h2d.Tile.
| LuxeLibrary      | working      | Luxe                            | Luxe               | Luxe :) | many Sprite entities allocations
| [KhaG2](https://github.com/sh-dave/SpriterHaxeEngine/blob/dev/spriter/library/KhaG2Library.hx) | waiting for pullrequest | | Kha | Kha | use a cache for TextureAsset. But there are many Anonymous Structure allocations.
| [KhaPunk](https://github.com/sh-dave/SpriterHaxeEngine/blob/dev/spriter/library/KhaPunkLibrary.hx) | waiting for pullrequest | Use HaxePunk | Kha | Kha & HaxePunk | no data
| [FlambeLibrary](https://github.com/quinnhoener/SpriterHaxeEngine/blob/flambe_support/spriter/library/FlambeLibrary.hx) | waiting for pullrequest | use Spriter v1 | Flambe | Flambe :) | no data
