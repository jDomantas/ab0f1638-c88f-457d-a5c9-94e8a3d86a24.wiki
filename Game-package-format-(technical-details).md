Game package is a single zip file (probably with some custom extension) that contains game code and assets. Its folder structure is this:

```
assets/
    foo.png
    bar.png
    ...
code.wasm
```

The core of the game is the code, which will be in a single WebAssembly module. Its exports will correspond to the following rust API (wip):

```rust
#[repr(transparent)]
struct Handle(u32);

fn initial_world() -> Handle;
fn update_world(world: Handle) -> Handle;
fn update_player(world: Handle, player_id: Handle, input: Handle) -> Handle;
fn add_player(world: Handle, player_id: Handle) -> Handle;
fn remove_player(world: Handle, player_id: Handle) -> Handle;
fn generate_player_id() -> Handle;
fn allocate_buffer(size: u32) -> Handle;
fn free_handle(handle: Handle);
fn buffer_ptr(buffer: Handle) -> u32;
fn buffer_size(buffer: Handle) -> u32;
fn deserialize_world(buffer: Handle) -> Handle;
fn serialize_world(world: Handle) -> Handle;
fn deserialize_input(buffer: Handle) -> Handle;
fn serialize_input(input: Handle) -> Handle;
```

All functions except `free_handle` don't take ownership of their arguments, and return an owned handle. `free_handle` (as the name suggests) frees the handle, and using the same handle ever again will probably corrupt module's heap.

Currently missing stuff includes:

* reading actual input from keyboard/mouse
* rendering
* sounds
