# unexplored-territories

simple textual game written in `rust`

## Structure and implementation

the game engine revolves around some foundational core components, like: `Artifact`, `Command`, `Scene` and `Parser` (some more may be added in the future as new feature)

those components combined together creates the concrete running instance of the game, separating responsibilities and concerns. Such components are intentionally generic and abstract, to catch the essential core of game components abstraction and easily handle interaction between game components.

As a generic, Layman terms, overview, base idea is that everything "concrete" in the game is an `Artifact`, even the game itself. `Artifact`s can contain other `Artifact`s and can connect to `Scene`s through their `exits`. All interactions between user (or other source) input, `Artifact`s and game `State` are handled by `Scene`s, using `Commands` to run the specific logic. Another core function of the `Scene` component is rendering output to the screen. For better isolation and maitenability, all logic specific to user input processing is handled by standalone `Parser` component

for further insights, check module or feature wiki:
* [`Artifact`](https://github.com/TheShooter89/unexploredterritories/wiki/Artifact)
* [`Scene`](https://github.com/TheShooter89/unexploredterritories/wiki/Scene)
* [`State`](https://github.com/TheShooter89/unexploredterritories/wiki/State)
* [`Command`]()
* [`Parser`]()