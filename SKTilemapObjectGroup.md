# SKTilemapObjectGroup
`class SKTilemapObjectGroup : Equatable, Hashable`

### Overview
An object group loaded from a .tmx file. Contains all objects within that group, plus useful ways to filter and get those objects.

## Properties

* **name**: `let name: String` - _The name of this object group._
* **objects**: `private var objects: Set<SKTilemapObject>` - _The objects this object group contains._
* **tilemap**: `let tilemap: SKTilemap` - _The tilemap this object group belongs to._
* **properties**: `var properties: [String : String]` - _The sprite of this tile._

## Functions
### Initialization

* **init** `init(tileData: SKTilemapTileData)`