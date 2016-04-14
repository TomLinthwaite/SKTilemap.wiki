# SKTilemapTile
`class SKTilemapTile : SKNode`

### Overview
SKTilemapTile objects are those added to SKTilemapLayers and drawn to screen. They represent a SKTilemapTileData object from a tileset.

## Properties

* **tileData**: `let tileData: SKTilemapTileData` - _The tile data this tile represents._
* **sprite**: `let sprite: SKSpriteNode` - _The sprite of this tile._

## Functions
### Initialization

* **init** `init(tileData: SKTilemapTileData)`

### Animation

* **playAnimation** `func playAnimation(tilemap: SKTilemap, loopForever: Bool = true)`
* **stopAnimation** `func stopAnimation()`