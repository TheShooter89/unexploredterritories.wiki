# Overview

`Scene` entity act as an orchestrator between `State`, user `Commands`, screen output and scene transition to move around the game

An instance of `Scene` is responsible for:
* parse user `Commands`
* apply `Command` using its "source" `Artifact` and its children
* update `State`
* render new `State` to screen
* update current `Scene` in `State`

> additionally, `Scene` may trigger `intro()` or `leaving()` hooks for pre/post `Scene`