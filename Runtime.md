# Network integration

It is possible to make a multiplayer game using Runtime.
To do this, you must use a NetworkHandler.

A NetworkHandler is a class responsible for network management within Runtime.
You can set a NetworkHandler via the `setNetworkHandler` function. \
Each NetworkHandler is represented by a class that extends NetworkHandler class

```C++
#include "Runtime/NetworkHandler.hpp

class CustomNetworkHandler : public NetworkHandler
{

}
```

## How does the NetworkHandler work?

Here is the NetworkHandler class, as you can see it is an interface.
```C++
class NetworkHandler
{
public:
    virtual ~NetworkHandler() = default;

    virtual void init(const std::string &ip, const int port) = 0;

    virtual void destroy() = 0;

    virtual void update() = 0;
};
```
If the NetworkHandler has been defined, the update function will be called in the Runtime update function.
The init and destroy are not called and must be called if necessary (outside of Runtime).

## I don't want to create my own NetworkHandler

No problem !
To make it easier for you to create an online game, we offer our own NetworkHandler, one for the client, one for the server. These NetworkHandler follow our protocol available [here](https://github.com/Sinan-Karakaya/R-Type/blob/main/docs/rfc-42656.txt).
Also see [network wiki](https://github.com/Sinan-Karakaya/R-Type/wiki/Network).