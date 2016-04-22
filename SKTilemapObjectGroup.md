# SKTilemapObjectGroup
`class SKTilemapObjectGroup : Equatable, Hashable`

### Overview
An object group loaded from a .tmx file. Contains all objects within that group, plus useful ways to filter and get those objects.

## Properties

* **name**: `let name: String` - _The name of this object group._
* **objects**: `private var objects: Set<SKTilemapObject>` - _The objects this object group contains._
* **tilemap**: `let tilemap: SKTilemap` - _The tilemap this object group belongs to._
* **properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization

* **init** `init?(tilemap: SKTilemap, tmxParserAttributes attributes: [String : String])`

### Objects

* **addObject** `func addObject(object: SKTilemapObject) -> SKTilemapObject?`
* **getObject** `func getObject(id id: Int) -> SKTilemapObject?`
* **getObjectAtCoord** `func getObjectAtCoord(x: Int, _ y: Int) -> SKTilemapObject?`
* **getObjectAtCoord** `func getObjectAtCoord(coord: CGPoint) -> SKTilemapObject?`
* **getObjects** `func getObjects(name name: String) -> [SKTilemapObject]`
* **getObjects** `func getObjects(type type: String) -> [SKTilemapObject]`