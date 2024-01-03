# Network integration

It is possible to make a multiplayer game using Runtime.
To do this, you must use a NetworkHandler.

Un NetworkHandler est une classe en charge de la gestion du réseau au sein du Runtime.
Vous pouvez set un NetworkHandler via la fonction `setNetworkHandler`

Each NetworkHandler is represented by a class that extends NetworkHandler class

```C++
#include "Runtime/NetworkHandler.hpp

class CustomNetworkHandler : public NetworkHandler
{

}
```

To make it easier for you to create an online game, we offer our own NetworkHandler, one for the client, one for the server. These NetworkHandler follow our protocol available [here](https://github.com/Sinan-Karakaya/R-Type/blob/main/docs/rfc-42656.txt)