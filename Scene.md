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