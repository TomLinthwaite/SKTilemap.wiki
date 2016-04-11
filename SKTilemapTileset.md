# SKTilemapTileset
`class SKTilemapTileset : Equatable, Hashable`

### Overview
An SKTilemapTileset objects contains a set of SKTilemapTileData that defines an individual tile. A tileset can be made from a sprite sheet or individual images.

## Properties

* **firstGid**: `let firstGID: Int` - _The first GID of data within the tileset._
* **name**: `let name: String` - _The name of this tileset. This name should be unique per tileset added to the tilemap._
* **source**: `var source = ""` - _The filename of the source image used for this tileset. This will only be used if the tileset was created from a single image._
* **spacing**: `var spacing = 0` - _Spacing in pixels between tiles within the source image. Only used when creating tiles from a single image (sprite sheet)._
* **margin**: `var margin = 0` - _Margin in pixels around the edges of the source image. Only used when creating tiles from a single image. (sprite sheet)_
* **tileSize**: let tileSize: CGSize` - _The size of each tile._
* **tileOffset**: `var tileOffset = CGPointZero` - _Offset from tile position when drawing tiles._
* **tileData**: `private var tileData: Set<SKTilemapTileData>` - _A set containing all of the tile data for this tileset._
* **properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization

* **init** `init(name: String, firstGID: Int, tileSize: CGSize, tileOffset: CGPoint = CGPointZero)`
* **init** `init?(tmxParserAttributes attributes: [String : String])`

### Tile Data

* **addTileData** `func addTileData(spriteSheet source: String)`
* **addTileData** `func addTileData(id id: Int, texture: SKTexture) -> SKTilemapTileData?`
* **addTileData** `func addTileData(id id: Int, imageNamed source: String) -> SKTilemapTileData?`
* **getTileData** `func getTileData(id id: Int) -> SKTilemapTileData?`