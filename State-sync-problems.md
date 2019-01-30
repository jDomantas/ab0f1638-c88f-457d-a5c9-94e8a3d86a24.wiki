*delay* is latency/frame time. Client should always be *delay* ticks behind server. That is, if the server is currently at world tick *n*, client should be at tick *n - delay*.

When client is on tick *n*, it constructs `Input` from input devices, tags it with tick number *n + 2 \* delay*, and sends it to the server. When server receives this message, it stores the input on the appropriate tick. As the client is behind *delay* ticks and the transmission should have taken another *delay* ticks, when the input arrives it should be for the tick that the server it just about to execute. Server executes the tick with the inputs it has, and sends that batch of inputs to all clients. This batch will arrive to clients on server tick *n + 3 \* delay* and as the clients are *delay* ticks behind, they will be on tick *n + 2 \* delay* and will be able to proceed with the simulation.

The main problem: client has to maintain the spot of being exactly-ish *delay* ticks behind the server.
* If the client is too much ahead, then occasionally it might not receive input batch from the server in time. It will have to pause the simulation until the inputs arrive.
* If the client is too far behind, then the inputs it sends will arrive to the server too late and will be dropped. This will be bad for player controls, as at first they will look normal due to client side prediction, but will rewind to older state once shared simulation with server-accepted inputs catches up.

## Simulation algorithm (rough idea, not accounting for catching up/slowing down):

### Client

* Every tick, construct `Input` from input devices, tag it with frame number *current_tick + 2 \* delay*, send it to the server, and also store it locally.
* Advance game state with inputs received from server that are for the current tick. If inputs haven't arrived yet there's no other option but wait.
* Discard all locally stored inputs that are older than current simulation tick (as they should have been in the server-sent input batches and thus were already applied)
* Before rendering, use all locally stored inputs to update current player state (this is client side prediction).

### Server

* When receiving an input message from the client:
    * If it is older than current simulation tick, discard it.
    * If the last input sent by this client is for frame *n*, then this input should be for frame *n + 1*. If not, then the client is doing something funny and might as well be disconnected.
    * If the input is for tick that is far ahead, then the client is doing something funny. A client's simulation can never be ahead of the server as the client needs to receive inputs from the server. In this case its probably fine to either discard the input or disconnect the client.
    * If everything is fine, then store this input for the tick it was tagged for.
* When executing simulation tick:
    * Advance world state
    * Advance all players whose inputs are stored for that tick.
    * Send that batch of inputs to all clients.