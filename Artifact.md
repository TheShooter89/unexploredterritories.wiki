# Overview

at the deepest core of the game is the `Artifact` entity, everything "concrete" in the game is an `Artifact` instance

each `Artifact`s contain a set of `Property` that gives its shape and handles complex internal state in a straightforward way

capabilities of an `Artifact` are inferred by the set of properties of the intance itself, for example

a _room_:
> if `Artifact` represents a room, it will hold `Exits` property that lists other `Artifact`s references where player can jump to

a _shotgun_:
> if `Artifact` represents a weapon like a shotgun, it will hold `Ammo` property

# Implementation

herebelow an idea of implementation (intentionally incomplete) for Artifact entity and pluggable `properties` defined as `struct`s

such ideas are heavily inspired by ECS (Entity Component Systems) pattern, with some georgious insights from [this article](https://ianjk.com/ecs-in-rust/) on building a simple `ecs` in Rust and [this tutorial](https://www.riskpeep.com/2022/08/make-text-adventure-game-rust-2.html) about building a textual game in Rust

```rust
use std::collections::HashMap;

#[derive(Debug)]
pub enum Property {
    Name(NameProperty),
    Description(DescriptionProperty),
    Health(HealthProperty),
    // Add more variants as needed
}

#[derive(Debug)]
pub struct NameProperty {
    value: String,
}

impl NameProperty {
    pub fn new(value: String) -> Self {
        NameProperty { value }
    }

    pub fn change(&mut self, new_name: String) {
        self.value = new_name;
    }
}

#[derive(Debug)]
pub struct DescriptionProperty {
    value: String,
}

impl DescriptionProperty {
    pub fn new(value: String) -> Self {
        DescriptionProperty { value }
    }

    // Add methods specific to DescriptionProperty
}

#[derive(Debug)]
pub struct HealthProperty {
    current: i32,
}

impl HealthProperty {
    pub fn new(current: i32) -> Self {
        HealthProperty { current }
    }

    pub fn decrease(&mut self, hitpoints: i32) {
        self.current -= hitpoints;
    }
}

#[derive(Debug)]
pub struct Artifact {
    properties: HashMap<Property, Box<dyn std::fmt::Debug>>,
}

impl Artifact {
    pub fn new() -> Self {
        Artifact {
            properties: HashMap::new(),
        }
    }

    pub fn add<P: Into<Property>, V: std::fmt::Debug>(&mut self, property: P, value: V) {
        self.properties.insert(property.into(), Box::new(value));
    }

    pub fn remove(&mut self, property: &Property) {
        self.properties.remove(property);
    }

    pub fn property<P: Into<Property>>(&self, property: P) -> Option<&Box<dyn std::fmt::Debug>> {
        self.properties.get(&property.into())
    }
}
```

and usage example:

```rust
fn main() {
    let mut artifact = Artifact::new();

    let name_prop = Property::Name(NameProperty::new("Alice".to_string()));
    artifact.add(Property::Name, name_prop);

    let description_prop = Property::Description(DescriptionProperty::new("Sample description".to_string()));
    artifact.add(Property::Description, description_prop);

    if let Some(property) = artifact.properties.get_mut(&Property::Name) {
        if let Some(name) = property.downcast_mut::<NameProperty>() {
            name.change("Bob".to_string());
            println!("New name: {:?}", name);
        }
    }

    if let Some(property) = artifact.property(Property::Description) {
        println!("Description: {:?}", property);
    }

    artifact.remove(&Property::Name);

    println!("Artifact properties: {:?}", artifact.properties);
}
```

# API

## Overview

APIs for `Artifact` entities revolves around `Property` and `Artifact` implementation
An `Artifact` holds a `properties` field composed by a list of `Property` owned instances

## Property
properties available to all `Artifact` structs are implemented as a `Property` enum and represent both the shape and the state of the `Artifact` itself

`Property` instances are build using a corresponding `PropertyArgs` type argument, that defines property-specific fields

each `Property` variant has its own methods as well, that should be the standard way to mutate the property state

### Example implementation

```rust
use std::collections::HashMap;

#[derive(Debug)]
pub enum Property {
    Name(NameProperty),
    Description(DescriptionProperty),
    Health(HealthProperty),
    // Add more variants as needed
}

#[derive(Debug)]
pub struct NameProperty {
    value: String,
}

impl NameProperty {
    pub fn new(value: String) -> Self {
        NameProperty { value }
    }

    pub fn change(&mut self, new_name: String) {
        self.value = new_name;
    }
}

#[derive(Debug)]
pub struct DescriptionProperty {
    value: String,
}

impl DescriptionProperty {
    pub fn new(value: String) -> Self {
        DescriptionProperty { value }
    }

    // Add methods specific to DescriptionProperty
}

#[derive(Debug)]
pub struct HealthProperty {
    current: i32,
}

impl HealthProperty {
    pub fn new(current: i32) -> Self {
        HealthProperty { current }
    }

    pub fn decrease(&mut self, hitpoints: i32) {
        self.current -= hitpoints;
    }
}

fn main() {
    let mut property_hashmap: HashMap<Property, Box<dyn std::fmt::Debug>> = HashMap::new();

    let health_prop = Property::Health(HealthProperty::new(98));
    property_hashmap.insert(Property::Health, Box::new(health_prop));

    let name_prop = Property::Name(NameProperty::new("Alice".to_string()));
    property_hashmap.insert(Property::Name, Box::new(name_prop));

    let description_prop = Property::Description(DescriptionProperty::new("Sample description".to_string()));
    property_hashmap.insert(Property::Description, Box::new(description_prop));

    if let Some(property) = property_hashmap.get_mut(&Property::Health) {
        if let Some(health) = property.downcast_mut::<HealthProperty>() {
            let current_health = &mut health.current;
            println!("Current health: {}", current_health);

            health.decrease(89);

            println!("Current health after decrease: {}", current_health);
        }
    }

    if let Some(property) = property_hashmap.get_mut(&Property::Name) {
        if let Some(name) = property.downcast_mut::<NameProperty>() {
            name.change("Bob".to_string());
            println!("New name: {:?}", name);
        }
    }

    if let Some(property) = property_hashmap.get(&Property::Description) {
        println!("Description: {:?}", property);
    }
}
```
### Props

| _enum_ Property | description |
| ------------------- | - |
| `Name` | name of the `Artifact` i.e. _"Lightsaber"_ |
| `Description` | description of the `Artifact` i.e. _"A real Jedi lightsaber"_ |
| `Items` | a list of `Artifact` references (or corresponding IDs - WIP)  of the `Artifact` as _String_ |

## Artifact

### Overview
_TODO_