# SKTilemap 
`class SKTilemap : SKNode`

### Overview
The SKTilemap class is the main class you will be using when dealing directly with your tilemap. It contains all of the tile layers, object groups and tilesets as well as other general settings for your map.

## Properties

* **version**: `var version: Double` - _The current version of the tilemap as defined in the .tmx file the map was loaded from._
* **size**: `let size: CGSize` - _The size of the tilemap in tiles._
* **tileSize**: `let tileSize: CGSize` - _The size of each tile within the tilemap._
* **orientation**: `let orientation: SKTilemapOrientation` - _Supported types at the moment are "Orthogonal" or "Isometric"_
* **tilesets**: `private var tilesets: Set<SKTilemapTileset>` - _Tilesets used by this tilemap._
* **tileLayers**: `private var tileLayers: Set<SKTilemapLayer>` - _Tile Layers the tilemap contains._
* **objectGroups**: `private var objectGroups: Set<SKTilemapObjectGroup>` - _Object Groups the tilemap contains._
* **displayBounds**: `var displayBounds: CGRect?` - _The display bounds the viewable area of this tilemap should be constrained to. Tiles positioned outside this rectangle will not be shown. This should speed up performance for large tilemaps. If this property is not set the SKView bounds will be used instead as default.._
* **enableTileClipping**: `var enableTileClipping: Bool` - _Set this to true to use tile clipping when rendering this tilemap. Must be set after the tilemap is either a descendant of a scene or the displayBounds property has been set._
* **alignment**: `var alignment: CGPoint` - _Used to set how the layers are aligned within the map much like an anchorPoint on a sprite node._
    + _0 - The layers left/bottom most edge will rest at 0 in the scene_
    + _0.5 - The center of the layer will rest at 0 in the scene_
    + _1 - The layers right/top most edge will rest at 0 in the scene_
* **properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization
* **init** `init(size: CGSize, tileSize: CGSize, orientation: SKTilemapOrientation)`
* **init** `init?(filename: String, tmxParserAttributes attributes: [String : String])`

### Tilesets

* **add** `func add(tileset tileset: SKTilemapTileset) -> SKTilemapTileset?`
* **getTileset** `func getTileset(name name: String) -> SKTilemapTileset?`
* **getTileData** `func getTileData(id id: Int) -> SKTileData?`

### Tile Layers

* **add** `func add(tileLayer tileLayer: SKTilemapLayer, zPosition: CGFloat? = nil) -> SKTilemapLayer?`
* **getLayers** `func getLayers() -> Set<SKTilemapLayer>`
* **getLayer** `func getLayer(name name: String) -> SKTilemapLayer?`
* **removeLayer** `func removeLayer(name name: String) -> SKTilemapLayer?`
* **centerLayer** `private func centerLayer(layer: SKTilemapLayer)`
* **clipTilesOutOfBounds** `func clipTilesOutOfBounds(scale: CGFloat = 1.0, tileBufferSize: CGFloat = 2)`

### Object Groups

* **add** `func add(objectGroup objectGroup: SKTilemapObjectGroup) -> SKTilemapObjectGroup?`
* **getObjectGroup** `func getObjectGroup(name name: String) -> SKTilemapObjectGroup?`

