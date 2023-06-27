## Overview

`State` entity holds a snapshot of current game global data shared and used by every other running parts of the game, as a _single source of truth_ for dynamic/derived data manipulation

all _Artifact_s and _Scene_s instances of the game are held inside a `State` instance, which is also responsible of their initialization

the `State` instance implements methods to save and load data through a serialization/deserialization pipeline, as well as persist/load such data on the disk writing and reading from file(s)
