# SKTilemapTileData
`class SKTilemapTileData : Equatable, Hashable`

### Overview
The SKTilemapTileData class is a unique representation or blueprint of a single tile within a tileset. The tileData itself is not added to a tilemap and is not seen visually. Instead you use the information within this data to create many SKTilemapTile objects.

## Properties

* **Version**: `var version: Double` - _The current version of the tilemap as defined in the .tmx file the map was loaded from._
* **ID**: `let id: Int` - _A unique ID used to identify this tileData within the tileset. If loading from a .tmx file this will be the GID._
* **Tileset**: `weak var tileset: SKTilemapTileset!` - _The tileset this tileData belongs to._
* **Texture**: `let texture: SKTexture` - _The texture used by SKTilemapTile objects that have this tileData."_
* **Source**: `private var tilesets: Set<SKTilemapTileset>` - _Contains the path to the original file used to load the texture. An empty string indicates the tileset used a sprite sheet to generate this tileData._
* **Properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization

* **init** `init(id: Int, texture: SKTexture, tileset: SKTilemapTileset)`
* **init** `init(id: Int, imageNamed source: String, tileset: SKTilemapTileset)`