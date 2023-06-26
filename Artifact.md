# `Artifact`

## Introduction

at the deepest core of the game is the `Artifact` entity.

everything "concrete" in the game is an `Artifact`, even the game itself. `Artifact`s can contain other `Artifact`s and can connect to `Scenes` through their `exits`

all `Artifact`s share the same properties blueprint, the type, role, capabilities of an `Artifact` are inferred by the set of properties of the intance itself, for example

a _room_:
> if `Artifact` represents a room, its `exits` property would not be `none` and would hold the list of other rooms (or open areas, for what matter) that are accessible from the current room, in the form of `Scene` entities

> at the same time, this room may hold some objects, which would be listed in `items` property, as `Artifact` entities

> the same pattern applies to other possible "room specific" properties, such as `areas` for explorable areas of the room

an _object_:
> if `Artifact` represents an object, `exits` property is `none` and `weight` property may be set to '9', while `powers` property may be `true` and holding the object magical powers in a form of `Artifact`s list

> objects can contain other objects (a pocket can contain coins and a key), stored in `items` property as a list of `Artifact`s

> the same pattern applies to other possible "object specific" properties, such as `hitpoints` for object maximum health or `current_hitpoints` for current object health

## Properties

herebelow are listed all `Artifact` objects properties 

### common
properties that are common to all `Artifact` objects

| _Artifact_ property | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `name` | _String_ | _“The Forest Clearing”_ | name of the artifact | this name will be used as default output text for titles and sections referred to this artifact |
| `name_code` | _String_ | _“FOREST_CLEARING”_ | a standardized constant-style name of the artifact | this is supposed to be used by other game modules/functions to programmatically identify the artifact |
| `description` | _String_ | _"A wide round space sorrounded by trees, so dense you cannot see past."_ | description of the artifact | this description will be used as default printed output for any artifact outside interaction |
| `items` | _Vec\<Artifact\>_ |   | list of item contained inside the artifact or within its reach | items listed here are ALWAYS visible/accessible from the `Artifact` perspective: if it’s a box, items is the list of object you can find opening the box, nevertheless, if `Artifact` is a room, `items` is the list of objects you can see/find inside this room and if the above mentioned box is inside the room this list will contain only a reference to the box itself rather than its child content |

### Room
properties of an `Artifact` representing a room
some properties may be in common with other `Artifact` object blueprints (i.e.: `items` property is in common between `Room` and `ObjectContainer`)

| _Artifact_ property | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `exits` | _Vec\<Artifact\>_ |   | list of connection with other `Scene` where user can navigate to |   |
| `items` | _Vec\<Artifact\>_ |   | list of objects you can see/find inside this room | items listed here are ALWAYS visible/accessible from the `Artifact` perspective: if there's a box containting other items inside the room, this list will contain only a reference to the box itself rather than its child content |
| `areas` | _Vec\<Artifact\>_ |   | list of `Artifact` areas (or parts) user can explore/inspect |   |

