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
    Name(NameProperty),
    Description(DescriptionProperty),
    Exits(ExitsProperty),
    Items(ItemsProperty),
    Commands(CommandsProperty),
    Health(HealthProperty),
}

struct NameProperty {
    value: String,
}

impl NameProperty {
    fn new(value: String) -> Self {
        NameProperty { value }
    }
}

struct DescriptionProperty {
    value: String,
}

impl DescriptionProperty {
    fn new(value: String) -> Self {
        DescriptionProperty { value }
    }
}

struct ExitsProperty {
    value: Vec<String>,
}

impl ExitsProperty {
    fn new(value: Vec<String>) -> Self {
        ExitsProperty { value }
    }
}

struct ItemsProperty {
    value: Vec<String>,
}

impl ItemsProperty {
    fn new(value: Vec<String>) -> Self {
        ItemsProperty { value }
    }
}

struct CommandsProperty {
    value: Vec<String>,
}

impl CommandsProperty {
    fn new(value: Vec<String>) -> Self {
        CommandsProperty { value }
    }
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
    properties: HashMap<Property, Box<dyn PropertyTrait>>,
}

impl Artifact {
    fn new() -> Self {
        let mut properties = HashMap::new();
        properties.insert(Property::Name(NameProperty::new(String::new())), Box::new(NameProperty::new(String::new())) as Box<dyn PropertyTrait>);
        properties.insert(Property::Description(DescriptionProperty::new(String::new())), Box::new(DescriptionProperty::new(String::new())) as Box<dyn PropertyTrait>);
        properties.insert(Property::Exits(ExitsProperty::new(Vec::new())), Box::new(ExitsProperty::new(Vec::new())) as Box<dyn PropertyTrait>);
        properties.insert(Property::Items(ItemsProperty::new(Vec::new())), Box::new(ItemsProperty::new(Vec::new())) as Box<dyn PropertyTrait>);
        properties.insert(Property::Commands(CommandsProperty::new(Vec::new())), Box::new(CommandsProperty::new(Vec::new())) as Box<dyn PropertyTrait>);
        Artifact { properties }
    }

    fn add_property<P>(&mut self, key: Property, value: P)
    where
        P: Into<Box<dyn PropertyTrait>>,
    {
        self.properties.insert(key, value.into());
    }

    fn replace_property<P>(&mut self, key: Property, value: P)
    where
        P: Into<Box<dyn PropertyTrait>>,
    {
        self.properties.insert(key, value.into());
    }

    fn remove_property(&mut self, key: &Property) {
        self.properties.remove(key);
    }

    fn get_property(&self, key: &Property) -> Option<&dyn PropertyTrait> {
        self.properties.get(key).map(|p| p.as_ref())
    }

    fn get_property_mut(&mut self, key: &Property) -> Option<&mut dyn PropertyTrait> {
        self.properties.get_mut(key).map(|p| p.as_mut())
    }
}

trait PropertyTrait {}

impl PropertyTrait for NameProperty {}
impl PropertyTrait for DescriptionProperty {}
impl PropertyTrait for ExitsProperty {}
impl PropertyTrait for ItemsProperty {}
impl PropertyTrait for CommandsProperty {}
impl PropertyTrait for HealthProperty {}

fn main() {
    let mut artifact = Artifact::new();

    artifact.add_property(Property::Commands, Property::Commands(CommandsProperty::new(vec!["command1".to_string(), "command2".to_string()])));
    artifact.add_property(Property::Health, Property::Health(HealthProperty::new(98)));
    artifact.add_property(Property::Name, Property::Name(NameProperty::new("Custom Name".to_string())));

    if let Some(name) = artifact.get_property(&Property::Name) {
        if let Some(name_property) = name.downcast_ref::<NameProperty>() {
            println!("Name: {}", name_property.value);
        }
    }

    if let Some(description) = artifact.get_property(&Property::Description) {
        if let Some(description_property) = description.downcast_ref::<DescriptionProperty>() {
            println!("Description: {}", description_property.value);
        }
    }

    if let Some(commands) = artifact.get_property(&Property::Commands) {
        if let Some(commands_property) = commands.downcast_ref::<CommandsProperty>() {
            for command in &commands_property.value {
                println!("Command: {}", command);
            }
        }
    }

    if let Some(health) = artifact.get_property(&Property::Health) {
        if let Some(health_property) = health.downcast_ref::<HealthProperty>() {
            println!("Health: {}", health_property.value);
        }
    }

    artifact.remove_property(&Property::Commands);

    if artifact.get_property(&Property::Commands).is_none() {
        println!("Commands property removed.");
    }
}
```

