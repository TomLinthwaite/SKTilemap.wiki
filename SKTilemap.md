# SKTilemap 
`class SKTilemap : SKNode`

### Overview
The SKTilemap class is the main class you will be using when dealing directly with your tilemap. It contains all of the tile layers, object groups and tilesets as well as other general settings for your map.

## Initialization
* **init** `init(size: CGSize, tileSize: CGSize, orientation: SKTilemapOrientation)`
* **init** `init?(filename: String, tmxParserAttributes attributes: [String : String])`

## Properties

* **Version**: `var version: Double` - _The current version of the tilemap as defined in the .tmx file the map was loaded from._
* **Size**: `let size: CGSize` - _The size of the tilemap in tiles._
* **Tile Size**: `let tileSize: CGSize` - _The size of each tile within the tilemap._
* **Orientation**: `let orientation: SKTilemapOrientation` - _Supported types at the moment are "Orthogonal" or "Isometric"_
* **Tilesets**: `private var tilesets: Set<SKTilemapTileset>` - _Tilesets used by this tilemap._
* **Tile Layers**: `private var tileLayers: Set<SKTilemapLayer>` - _Tile Layers the tilemap contains._
* **Object Groups**: `private var objectGroups: Set<SKTilemapObjectGroup>` - _Object Groups the tilemap contains._
* **Properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Tilesets

* **add** `func add(tileset tileset: SKTilemapTileset) -> SKTilemapTileset?`
* **getTileset** `func getTileset(name name: String) -> SKTilemapTileset?`
* **getTileData** `func getTileData(id id: Int) -> SKTileData?`

### Tile Layers

* **add** `func add(tileLayer tileLayer: SKTilemapLayer, zPosition: CGFloat? = nil) -> SKTilemapLayer?`
* **getLayer** `func getLayer(name name: String) -> SKTilemapLayer?`
* **removeLayer** `func removeLayer(name name: String) -> SKTilemapLayer?`
* **centerLayer** `private func centerLayer(layer: SKTilemapLayer)`

### Object Groups

* **add** `func add(objectGroup objectGroup: SKTilemapObjectGroup) -> SKTilemapObjectGroup?`
* **getObjectGroup** `func getObjectGroup(name name: String) -> SKTilemapObjectGroup?`

