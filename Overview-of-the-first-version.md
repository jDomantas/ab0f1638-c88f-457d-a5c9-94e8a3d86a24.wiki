# Main components

There will be three components:
1. Compiler/bundler/zipper - builds game "zip" from source + assets.
2. Server - runs game "zip", serves web client, allows connecting through websockets.
3. Client - runs in browser, runs game client.

# Engine API

Users of the engine would have to implement the following interface:

```haskell
type World
type Input

init :: Seed -> World
update :: World -> World
updatePlayer :: PlayerId -> Input -> World -> World
addPlayer :: PlayerId -> World -> World
removePlayer :: PlayerId -> World -> World
createInput :: RawInput -> Input
render :: PlayerId -> World -> List DrawCall
```

# Resource loading

During game compilation compiler looks at contents of some folder (like `textures/`), and generates a module that has all textures as constants. Those constants can be used to form `DrawCall`s. Loading of actual files is taken care of by the engine.

So if you had a couple of textures:

```
textures/
    foo.png
    bar.png
```

Then you would get an auto-generated module that looks something like this:

```haskell
module Textures

foo :: Texture
bar :: Texture
```

You could then use these values for rendering, and the engine would automatically take care of loading the actual textures from files.

# Tasks

1. Figure out what WebAssembly module API would correspond to engine API.
2. Figure out how exactly game state would be synchronized.
3. Implement the client:
    1. Game engine part: rendering, input, game loop,
    2. Communication with server.
4. Implement the server:
    1. Game loop,
    2. Communication with clients.
5. Invent a programming language, and write a compiler.