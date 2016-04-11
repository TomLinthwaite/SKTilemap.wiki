# SKTilemapObject
`class SKTilemapObject : Equatable, Hashable`

### Overview

## Properties

* **id**: `let id: Int` - _A unique ID for this object._
* **position**: `let position: CGPoint` - _The position of this object on the tilemap. This position will be taken straight from the .tmx file and will need converting._
* **coord**: `var coord: CGPoint` - _The map coordinate of the position of this object. Has already been converted and is preferred when finding the actual "position" of this object._
* **size**: `let size: CGSize` - _The size of this object in pixels._
* **name**: `let name: String` - _The name of this object._
* **type**: `let type: String` - _The type of this object._
* **objectGroup**: `let objectGroup: SKTilemapObjectGroup` - _The object group this object belongs to._
* **properties**: `var properties: [String : String]` - _Properties as defined in the .tmx file the map was loaded from._

## Functions
### Initialization

* **init** `init?(objectGroup: SKTilemapObjectGroup, tmxParserAttributes attributes: [String : String])`