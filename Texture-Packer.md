dependency: 
`haxelib install openfl`
`haxelib install tilelayer`

You can use many different atlases. SpriterHaxeEngine generates Tilesheet from:

### SpriterHaxeEngine
Custom Sparrow tilesheet definition xml. Has smaller tags and attributes name and use positive value for FrameX/FrameY

Create the xml with TexturePacker:
In TexturePacker preferences, set texturePackerExporter folder as your custom exporter directory or copy spriterhaxeengine folder to your custom exporter directory.

Parse the xml to use in your project:

     AtlasUtil.getCustomSparrowTilesheet(atlasImage, xml);

### Spriter
Allow to use the json file exported from Spriter.

     AtlasUtil.getSpriterTilesheet(atlasImage, json);


