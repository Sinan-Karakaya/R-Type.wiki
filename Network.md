**How to create a multiplayer game ?**

First, you need to know whether you want to use our protocol or not.
If you want to use our protocol, [click here](#create-a-multiplayer-game-with-our-protocol). \
You want to implement your own protocol, [click here](#create-your-own-protocol-and-implement-it).

# Create a multiplayer game with our protocol

Our network protocol works via UDP with a Packet system. Its overall operation and all packets are described in [RFC-42656](https://github.com/Sinan-Karakaya/R-Type/blob/main/docs/rfc-42656.txt). \
You must use the client and server provided with the Runtime or create your own, implementing the ClientNetworkHandler and the ServerNetworkHandler. [Learn more about the NetworkHandler](https://github.com/Sinan-Karakaya/R-Type/wiki/Runtime#network-integration).

When creating your game, the network will allow you to carry out several communications between a client and the server. \
## Connection of a player, assign an entity
When launching the ServerNetworkHandler, it retrieves all the entities having the **Controllable** component. These entities represent players for the ServerNetworkHandler.

When a player connects, an entity will be assigned to them. This entity will be drawn from the list of entities retrieved when the server is launched.

## Send a player's position
It is possible to send the player's position to the server in this way:
```Lua
networkSendPosToServer(e) -- e corresponding to entity
```
Note: Only the position of the entity assigned to the player is taken into account when sending position

When a position is received by the server, the `onEntityMove` function is called. It must be located in the script corresponding to the entity to be correctly called. \
The position of the entity is not automatically updated if the script attached to the entity contains an `onEntityMove` function.
```Lua
function onEntityMove(e, x, y, dx, dy)
    -- do some stuff with new position, like assign position to entity
end
```
On the other hand, if no script implements the onEntityMove function, the server, by default, changes the player's position for server.

## Send input to server
It is also possible to directly report to the server that a player has performed an action.
```Lua
networkSendInputToServer("input")
```
The input can be whatever you want, there is no limitation in the name. \
When an input is received by the server, the `onClientInput` function is called. This function must be located in a script linked to the player entity for it to work.
```Lua
function onClientInput(entity, input)
    -- Do some stuff
end
```

## Update entity for all clients
You can update an entity on the server side and broadcast its change to all connected clients.
```Lua
networkSendEntityUpdateToAll(entity)
```
The client side update is done automatically.

Currently, the client has no way of knowing if its packets have been received by the server. However, this is not expected to be done immediately.

# Create your own protocol and implement it

You can create your own implementation of your own protocol.
To do this, you must create one or more classes inheriting from **NetworkHandler**.

More information on this point [here](https://github.com/Sinan-Karakaya/R-Type/wiki/Runtime#network-integration)
