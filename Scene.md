# Overview
`Scene` entity act as an orchestrator between `State`, user `Commands`, screen output and scene transition to move around the game

An instance of `Scene` is responsible for:
* spin up user input loop
* parse user `Commands`
* apply `Command` using its "source" current `Artifact` and its children, from `State`
* update `State`
* render new `State` to screen
* update current source `Artifact` in `State` if necessary

> additionally, `Scene` may trigger `intro()` or `leaving()` hooks for pre/post `Scene`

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
