# Main components

User of the engine will see two components:

1. Compiler - compiles game source and textures into a game package.
2. Server - runs game package, serves a client through http to allow playing in the browser. The client would automatically connect to that server and immediately join the game.

# Engine API

To create a game you need to implement the following interface (haskellish syntax for now):

```haskell
type World
type Input

init :: World
update :: World -> World
updatePlayer :: PlayerId -> Input -> World -> World
addPlayer :: PlayerId -> World -> World
removePlayer :: PlayerId -> World -> World
createInput :: KeyboardState -> Input
render :: PlayerId -> World -> Rendering
```

With roughly the following types and functions provided by the library:

```haskell
type PlayerId

type KeyboardState
type Key
isKeyPressed :: Key -> KeyboardState -> Bool
wasKeyPressed :: Key -> KeyboardState -> Bool

type Color
type Rectangle
type Texture
type Rendering
drawRectangle :: Rectangle -> Color -> Rendering
drawTexture :: Rectangle -> Texture -> Rendering
drawMultiple :: List Rendering -> Rendering
```

Type `PlayerId` is comparable, and types `Color`, `Rectangle`, and `Key` have sensible constructors.

Texture loading will be handled automatically by the engine. For example, it the compiler could automatically create appropriate `Texture` constants based on what texture files are available.

# Features explicitly left out for later iterations

* High level libraries for game development
* Out of game UI
* More powerful rendering API
* More powerful input API (first version does not even have mouse input)
* Persisting player state between sessions
* Persisting world state
