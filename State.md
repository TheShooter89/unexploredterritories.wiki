# Overview

`State` entity holds a snapshot of current game global data shared and used by every other running parts of the game, as a _single source of truth_ for dynamic/derived data manipulation

all `Artifact`s and `Scene`s instances of the game are held inside a `State` instance, which is also responsible of their initialization

the `State` instance implements methods to save and load data through a serialization/deserialization pipeline, as well as persist/load such data on the disk writing and reading from file(s)

An instance of `State` is responsible for:
* keeping state lol

# Implementation
here below a loosely defined idea for `Scene` implementation:

```rust
use std::io::{self, Write};

// Struct representing an Artifact
struct Artifact {
    // Properties of the artifact
    // ...
}

// Struct representing the state of the game
struct State {
    artifacts: Vec<Artifact>,
    current_position: Option<usize>,
    current_input: Option<String>,
    easter_egg: bool,
}

// Type for Intro function
type Intro = fn(&mut State);

// Type for End function
type End = fn(&mut State);

// Type for Take function
type Take = fn(&mut State);

// Enum representing game commands
enum Command {
    Quit,
    LookAround,
    Inspect,
    Grab,
    Hold,
    Move,
}

// Struct representing a command target (Artifact in this case)
struct CommandTarget<'a> {
    artifact: &'a Artifact,
}

// Struct representing a parser
struct Parser<'a> {
    state: &'a mut State,
}

impl<'a> Parser<'a> {
    // Parse the user input and return a list of commands with their targets
    fn parse_input(&mut self, input: &str) -> Vec<(Command, Option<CommandTarget>)> {
        // Logic for parsing the input and returning commands
        // ...
        unimplemented!()
    }
}

fn clear_screen() {
    // Logic to clear the screen
    print!("\x1B[2J\x1B[1;1H");
    io::stdout().flush().unwrap();
}

fn print_message(message: &str) {
    println!("{}", message);
}

fn print_available_commands() {
    // Logic to print available commands
    print_message("Available Commands:");
    // ...
}

fn placeholder_callback(_: &mut State) {
    // Placeholder callback
}

fn welcome_message(state: &mut State) {
    print_message(&format!(
        "Welcome to Scene entity, this should run before Scene.play(). Current position: {:?}",
        state.current_position
    ));
}

fn goodbye_message(state: &mut State) {
    print_message(&format!(
        "Goodbye! Current position: {:?}",
        state.current_position
    ));
}

fn read_input(state: &mut State) {
    let mut parser = Parser { state };
    loop {
        // Read user input and update the state's current_input property
        // ...
        let commands = parser.parse_input(state.current_input.as_deref().unwrap_or(""));
        for (command, target) in commands {
            match command {
                Command::Quit => placeholder_callback(state),
                Command::LookAround => placeholder_callback(state),
                Command::Inspect => placeholder_callback(state),
                Command::Grab => placeholder_callback(state),
                Command::Hold => placeholder_callback(state),
                Command::Move => placeholder_callback(state),
            }
            if let Some(target) = target {
                println!("CommandTarget: {:?}", target.artifact);
            }
        }
        break; // Break the loop for simplicity
    }
}

fn main() {
    // Initialize the state
    let mut state = State {
        artifacts: vec![/* Populate artifacts here */],
        current_position: Some(5),
        current_input: None,
        easter_egg: false,
    };

    // Initialize the scene
    let mut scene = Scene {
        takes: Vec::new(),
        before: None,
        after: None,
    };

    // Add Take functions to the scene
    scene.take(clear_screen as Take);
    scene.beginning(welcome_message as Intro);
    scene.take(print_available_commands as Take);
    scene.take(read_input as Take);
    scene.take(placeholder_callback as Take); // Placeholder take function
    scene.take(clear_screen as Take);
    scene.end(goodbye_message as End);

    // Run the scene
    scene.intro(&mut state);
    scene.play(&mut state);
    scene.credits(&mut state);
}

// Struct representing a scene
struct Scene {
    takes: Vec<Take>,
    before: Option<Intro>,
    after: Option<End>,
}

impl Scene {
    // Add a Take function to the scene
    fn take(&mut self, take: Take) {
        self.takes.push(take);
    }

    // Set the Intro function for the scene
    fn beginning(&mut self, intro: Intro) {
        self.before = Some(intro);
    }

    // Set the End function for the scene
    fn end(&mut self, end: End) {
        self.after = Some(end);
    }

    // Run the Intro function
    fn intro(&mut self, state: &mut State) {
        if let Some(beginning) = self.before {
            beginning(state);
        }
    }

    // Run the End function
    fn credits(&mut self, state: &mut State) {
        if let Some(after) = self.after {
            after(state);
        }
    }

    // Run all the Take functions
    fn play(&mut self, state: &mut State) {
        for take in &self.takes {
            take(state);
        }
    }
}
```

# API
import `Scene` module
```rust
use Scene;
```

## Properties
`Scene` objects properties

| _Scene_ property | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `takes` | _Vec\<Take\>_ | _none_ | a vector of functions (aka _takes_) that will be executed in order, once `Scene`'s method `play()` will be called | _none_ |
| `clapboard` | _fn_ | _none_ | a function (aka _clapboard_) that will be used as `Scene` introduction/prerun | _none_ |

## Constructor
`Scene` objects constructor arguments

| _Scene_ argument | type | examples | description | NOTE |
| ------------------- | - | - | - | - |
| `state` | _&mut `State`_ | _none_ | a borrowed mutable ref to a `State` object | _none_ |

## Methods
`Scene` objects methods

| _Scene_ method | arg | arg type | arg desc | method return type | method description | NOTE |
| ------------------- | - | - | - | - | - | - |
| `intro` | _state_ | _&mut `State`_ | a borrowed mutable ref to a `State` object | _Option\<Ok, Err\>_ | a simple function to run as an introduction to the scene (usually before the `scene_1.play()` call) | | usually `intro()` is run before the `scene_1.play()` call |
| `take` | _new_take_ | _Take_ | a borrowed mutable ref to a `State` object | _Option\<Ok, Err\>_ | a simple function to run as an introduction to the scene (usually before the `scene_1.play()` call) | | usually `intro()` is run before the `scene_1.play()` call |
| `play` | _state_ | _&mut `State`_ | a borrowed mutable ref to a `State` object | _Option\<Ok, Err\>_ | run all the takes function in order | | _none_ |
