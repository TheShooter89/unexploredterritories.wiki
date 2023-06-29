# Overview

at the deepest core of the game is the `Artifact` entity.

everything "concrete" in the game is an `Artifact`, even the game itself. `Artifact`s can contain other `Artifact`s and can connect to `Scenes` through their `exits`

all `Artifact`s share the same properties blueprint, the type, role, capabilities of an `Artifact` are inferred by the set of properties of the intance itself, for example

a _room_:
> if `Artifact` represents a room, its `exits` property would not be `None` and would hold the list of other rooms (or open areas, for what matter) that are accessible from the current room, in the form of `Scene` entities

> at the same time, this room may hold some objects, which would be listed in `items` property, as `Artifact` entities

> the same pattern applies to other possible "room specific" properties, such as `areas` for explorable areas of the room

an _object_:
> if `Artifact` represents an object, `exits` property is `None` and `weight` property may be set to '9', while `powers` property may be `true` and holding the object magical powers in a form of `Artifact`s list

> objects can contain other objects (a pocket can contain coins and a key), stored in `items` property as a list of `Artifact`s

> the same pattern applies to other possible "object specific" properties, such as `hitpoints` for object maximum health or `current_hitpoints` for current object health

# Properties

herebelow are listed all `Artifact` objects properties 

## common
properties that are common to all `Artifact` objects

| _Artifact_ property | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `name` | _String_ | _“The Forest Clearing”_ | name of the artifact | this name will be used as default output text for titles and sections referred to this artifact |
| `name_code` | _String_ | _“FOREST_CLEARING”_ | a standardized constant-style name of the artifact | this is supposed to be used by other game modules/functions to programmatically identify the artifact |
| `description` | _String_ | _"A wide round space sorrounded by trees, so dense you cannot see past."_ | description of the artifact | this description will be used as default printed output for any artifact outside interaction |
| `items` | _Vec\<Artifact\>_ |   | list of item contained inside the artifact or within its reach | items listed here are ALWAYS visible/accessible from the `Artifact` perspective: if it’s a box, items is the list of object you can find opening the box, nevertheless, if `Artifact` is a room, `items` is the list of objects you can see/find inside this room and if the above mentioned box is inside the room this list will contain only a reference to the box itself rather than its child content |

## Room
properties of an `Artifact` representing a room
some properties may be in common with other `Artifact` object blueprints (i.e.: `items` property is in common between `Room` and `ObjectContainer`)

| _Artifact_ property | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `exits` | _Vec\<Artifact\>_ |   | list of connection with other `Scene` where user can navigate to |   |
| `items` | _Vec\<Artifact\>_ |   | list of objects you can see/find inside this room | items listed here are ALWAYS visible/accessible from the `Artifact` perspective: if there's a box containting other items inside the room, this list will contain only a reference to the box itself rather than its child content |
| `areas` | _Vec\<Artifact\>_ |   | list of `Artifact` areas (or parts) user can explore/inspect |   |

# Implementation example

herebelow an idea of implementation (intentionally incomplete) for Artifact entity and pluggable `properties` defined as `struct`s

such ideas are heavily inspired by ECS (Entity Component Systems) pattern, with some georgious insights from [this article](https://ianjk.com/ecs-in-rust/) on building a simple `ecs` in Rust and [this tutorial](https://www.riskpeep.com/2022/08/make-text-adventure-game-rust-2.html) about building a textual game in Rust

```rust
use std::collections::HashMap;

enum Property {
    Name(String),
    Description(String),
    Exits(Vec<String>),
    Items(Vec<String>),
    Commands(Vec<String>),
    Health(HealthProperty),
}

struct HealthProperty {
    value: i32,
}

impl HealthProperty {
    fn new(value: i32) -> Self {
        HealthProperty { value }
    }
}

struct Artifact {
    properties: HashMap<Property, Property>,
}

impl Artifact {
    fn new() -> Self {
        let mut properties = HashMap::new();
        properties.insert(Property::Name(String::new()), Property::Name(String::new()));
        properties.insert(Property::Description(String::new()), Property::Description(String::new()));
        properties.insert(Property::Exits(Vec::new()), Property::Exits(Vec::new()));
        properties.insert(Property::Items(Vec::new()), Property::Items(Vec::new()));
        Artifact { properties }
    }

    fn add_property(&mut self, key: Property, value: Property) {
        self.properties.insert(key, value);
    }

    fn replace_property(&mut self, key: Property, value: Property) {
        self.properties.insert(key, value);
    }

    fn remove_property(&mut self, key: &Property) {
        self.properties.remove(key);
    }

    fn get_property(&self, key: &Property) -> Option<&Property> {
        self.properties.get(key)
    }

    fn get_property_mut(&mut self, key: &Property) -> Option<&mut Property> {
        self.properties.get_mut(key)
    }
}

fn main() {
    let mut artifact = Artifact::new();

    artifact.add_property(Property::Commands(vec!["command1".to_string(), "command2".to_string()]));
    artifact.add_property(Property::Health, Property::Health(HealthProperty::new(98)));

    if let Some(name) = artifact.get_property(&Property::Name(String::new())) {
        if let Property::Name(name) = name {
            println!("Name: {}", name);
        }
    }

    if let Some(description) = artifact.get_property(&Property::Description(String::new())) {
        if let Property::Description(description) = description {
            println!("Description: {}", description);
        }
    }

    if let Some(commands) = artifact.get_property(&Property::Commands(vec!["command1".to_string(), "command2".to_string()])) {
        if let Property::Commands(commands) = commands {
            for command in commands {
                println!("Command: {}", command);
            }
        }
    }

    if let Some(health) = artifact.get_property(&Property::Health) {
        if let Property::Health(health) = health {
            println!("Health: {}", health.value);
        }
    }

    artifact.remove_property(&Property::Commands(vec!["command1".to_string(), "command2".to_string()]));

    if artifact.get_property(&Property::Commands(vec!["command1".to_string(), "command2".to_string()])).is_none() {
        println!("Commands property removed.");
    }
}
```

