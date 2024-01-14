# How it's work ?

ECS System

# project.json
```JSON
{
    "disabledSystems": [],
    "isMultiplayer": true,
    "name": "r-type-networked-game",
    "runtimeVersion": "0.2",
    "startScene": "assets/scenes/default.json"
}
```
The project.json is the basis of all your projects with our game engine. \
It contains important information for the project to work perfectly.

**DisabledSystems**: List of all systems you want disabled (only works with hardcoded ones) \
**isMultiplayer**: Define if your game is a multiplayer game \
**name**: It's pretty self-explanatory \
**runtimeVersion**: Runtime version, currently 0.2 \
**startScene**: Path to the first scene to be loaded by the runtime 

# Components

This is all componements available for entities

## Transform
```C++
sf::Vector2f position;
sf::Vector2f rotation;
sf::Vector2f scale;
```
Define position of entity

## Tag
```C++
char tag[256] = {0};
Utils::UUID uuid = {0};
```
Give an identifier to an entity

## Script
```C++
char paths[6][256] = {0};
sf::Clock clock;
```
To add some lua scripts to an entity.
Paths format is **filename.lua** .

## RigidBody
```C++
float mass = 1.f;
sf::Vector2f velocity = sf::Vector2f(0, 0);
sf::Vector2f acceleration = sf::Vector2f(0, 0);
bool useGravity = false;
bool isKinematic = false;
```
To do some physics.
If useGravity is set to true, PhysicSystem interact with entity.

## Drawable
```C++
sf::Sprite sprite;
sf::Texture texture;
sf::FloatRect rect = sf::FloatRect(0, 0, 100, 100);
char path[256] = {0};
bool isLoaded = false;
bool isCollidable = false;

bool isAnimated = false;
bool autoPlay = false;
int frameCount = 0;
int currentFrame = 0;
float frameDuration = 0.f;
float leftDecal = 0.f;
float startPosition = 0.f;
sf::Clock clock;
```
Texture file must be a PNG file.
Add sprite to entity.
If isAnimated is set to true, AnimationSystem interact with entity.

## CircleShape
```C++
sf::CircleShape circle = sf::CircleShape(10);
bool isCollidable = false;
```
To add circle shape.

## Controllable
```C++
std::unordered_map<std::string, sf::Keyboard::Key> inputs;

bool isServerControl = false;
bool isActive = false;
```
To add input detection to your entity.

## IAControllable
```C++
bool isActive = false;
char scriptPath[256] = {0};
sf::Clock clock;
```
Use this component to add a script and be able to easily activate/deactivate the operation of your entity.

## CollisionBox
```C++
float width = 0.f;
float height = 0.f;
```
Define a collision box

## UIRectangleElement
Not used for now

## Text
```C++
sf::Text text;

char fontPath[256] = {0};
char content[1024] = {0};
int fontSize = 0;
```
Create a text. Font path must be in this format: **font.ttf / font.otf**.

# Systems

Some systems are implemented hard. If you want to create more, create your own [lua scripts](#Scripting)!

## Moveable system
Handles the movement of scripts, circleshapes and texts based on the **Transform** component

## Animation System
Handle animation for entities with the **Drawable** component and the **isAnimated** option to true.

## Physic System
Adds gravity to entities with the **RigidBody** component and the **useGravity** option to true.

# Scripting

It is possible to add lua scripts to entities.

Concerning the list of functions linking the lua and the runtime, the functions called by the runtime to the lua, go [here](https://github.com/Sinan-Karakaya/R-Type/wiki/Editor#how-to-add-a-script-to-your-entity).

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