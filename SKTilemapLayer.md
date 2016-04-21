# SKTilemapLayer
`class SKTilemapLayer : SKNode`

### Overview
The SKTilemapLayer object contains all of the SKTilemapTile objects used to draw the layer.

## Properties

* **offset**: `let offset: CGPoint` - _The offset from the SKTilemap layer position._
* **tilemap**: `let tilemap: SKTilemap` - _The tilemap object this layer belongs to._
* **tiles**: `private var tiles: [[SKTilemapTile?]]` - _A 2D array representing the tiles belonging to this layer._
* **size**: `private var size: CGSize` - _Computed property. The size of the layer in tiles._
* **tileSize**: `private var tileSize: CGSize` - _Computed property. The size of each tile._
* **properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization

* **init** `init(tilemap: SKTilemap, name: String, offset: CGPoint = CGPointZero)`
* **init** `init?(tilemap: SKTilemap, tmxParserAttributes attributes: [String : String])`

### Tiles

* **initializeTilesWithData** `func initializeTilesWithData(data: [Int]) -> Bool`
* **isValidCoord** `func isValidCoord(x x: Int, y: Int) -> Bool`
* **removeTileAtCoord** `func removeTileAtCoord(x: Int, _ y: Int) -> SKTilemapTile?`
* **removeTileAtCoord** `func removeTileAtCoord(coord: CGPoint) -> SKTilemapTile?`
* **removeAllTiles** `func removeAllTiles()`
* **tileAtCoord** `func tileAtCoord(x: Int, _ y: Int) -> SKTilemapTile?`
* **tileAtCoord** `func tileAtCoord(coord: CGPoint) -> SKTilemapTile?`
* **tileAtPosition** `func tileAtPosition(positionInLayer: CGPoint) -> SKTilemapTile?`
* **tileAtScreenPosition** `func tileAtScreenPosition(position: CGPoint, offset: CGPoint = CGPointZero) -> SKTilemapTile?`
* **setTileAtCoord** `func setTileAtCoord(x: Int, _ y: Int, tile: SKTilemapTile?) -> (tileSet: SKTilemapTile?, tileRemoved: SKTilemapTile?)`
* **setTileAtCoord** `func setTileAtCoord(coord: CGPoint, tile: SKTilemapTile?) -> (tileSet: SKTilemapTile?, tileRemoved: SKTilemapTile?)`
* **setTileAtCoord** `func setTileAtCoord(x: Int, _ y: Int, id: Int) -> (tileSet: SKTilemapTile?, tileRemoved: SKTilemapTile?)`
* **setTileAtCoord** `func setTileAtCoord(coord: CGPoint, id: Int) -> (tileSet: SKTilemapTile?, tileRemoved: SKTilemapTile?)`
* **iOS Only**
    * **tileAtTouchPosition** `func tileAtTouchPosition(touch: UITouch, offset: CGPoint = CGPointZero) -> SKTilemapTile?`
* **OSX only**
    * **tileAtMousePosition** `func tileAtMousePosition(event: NSEvent, offset: CGPoint = CGPointZero) -> SKTilemapTile?`

### Tile Coordinates & Positioning

* **tilePositionAtCoord** `func tilePositionAtCoord(x: Int, _ y: Int, offset: CGPoint = CGPointZero) -> CGPoint`
* **coordAtPosition** `func coordAtPosition(positionInLayer: CGPoint, offset: CGPoint = CGPointZero, round: Bool = true) -> CGPoint?`
* **coordAtScreenPosition** `func coordAtScreenPosition(position: CGPoint, offset: CGPoint = CGPointZero, round: Bool = true, mustBeValid: Bool = true) -> CGPoint?`
* **clipTilesOutOfBounds** `func clipTilesOutOfBounds(bounds: CGRect? = nil, scale: CGFloat = 1.0, tileBufferSize: CGFloat = 2)`
* **iOS Only**
    * **coordAtTouchPosition** `func coordAtTouchPosition(touch: UITouch, offset: CGPoint = CGPointZero, round: Bool = true) -> CGPoint?`
* **OSX Only**
    * **coordAtMousePosition** `func coordAtMousePosition(event: NSEvent, offset: CGPoint = CGPointZero, round: Bool = true) -> CGPoint?`
