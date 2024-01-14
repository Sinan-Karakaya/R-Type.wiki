# Editor Tutorial

## Descritpion

The editor of the r-type Epitech project is a usefull tool that permise users to develop a little games easily like a really lighter version of unity.

In this tutorial you will see how to use the editor to create **entities**, **prefabs**, **scene** or how to add some **script**, at the end of this tutorial you'll be able to completely understand how the editor works and what you can actually do with it.

**Here are all the steps of the tutorial:**

- [How to start a project ?](#how-to-start-a-project)
- [How to create your first entity ?](#how-to-create-your-first-entity)
- [How to configure your entity ?](#how-to-configure-your-entity)
- [What is a prefab ?](#what-is-a-prefab)
- [How to add a script to your entity ?](#how-to-add-a-script-to-your-entity)
- [Project Settings](#project-settings)
- [Usefull Functions](#usefull-functions)
- [Some shortcuts](#some-shortcuts)
- [All Components](#all-components)

## How to start a project

### Create a new project

To begin a new project you first need set up and run the project *(don't hesitate to take a look on the readme if you don't know how to do it)*. Next you have to click on the **"Create Project"** case on the top left of the window in the center of the screen.

![create-project](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/12cdc98e-389f-4a6d-b89a-afba31843c81)


Then you have to choose a name for your project and a path where you want to save it. To make it first click on the button **Pick a path** and choose the path where you want to save your project. Then you can choose a name for your project in the text field **Project name**.

You should have something like this:

![create-project-fill](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/98286ebf-a8f5-4da6-8191-00a08cbeaf46)

Finally click on the button **Create** to create your project.

### Open a project

To open a project you first need set up and run the project *(don't hesitate to take a look on the readme if you don't know how to do it)*. Next you have to click on the **"Pick a path"** button and then load it by clicking on the second button **"Load"**.

![load-project](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/8298bb80-38e8-4bc8-b095-dd5c25f07507)

### Succesfully open a project

If you have successfully open a project you should have something like this:

![editor](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/fd13b595-3562-4dc8-bdb4-cc576710601b)

## How to create your first entity

Now that you have created your project you can start to create your first entity. To do it you have to click on the **"Add Entity"** button on the top right of the window in the center of the screen.

You should have something like this:

![add-entity](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/cbf87755-f1cc-4845-9ece-f591baf197a0)

If you click on the Entity you should see some details about it on the left of the screen :

![entity-details](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/9f3b6f88-3f02-46a3-ab6a-049188852a1a)

To learn about what you can do with the entity details go to the section [How to configure your entity](#how-to-configure-your-entity).

## How to configure your entity

Congratulations you have created your first entity ! Now you can configure it to make it look like what you want.

To do it we will take a look on the **inspector** on the left of the screen as you just saw above.

In the inspector you can see some details about your entity like his **Tag**, or all about our first component **Transorm**.

To configure a simple first visible entity you first need to change the **Tag** of your entity to **"Player"**. To do it you just have to click on the **Tag** field and write **"Player"** for our tutorial.

You should have something like this:

![inspector-player](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/ee5d0ad0-04ce-4279-bde6-c66a32430be6)

Then we will represent our player entity with a simple circle. To do it we will click on the button **Add Component** *(see the picture above)* and then click on the **CircleShape** component.

![inspector-circleShape](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/cd1fad0d-c6a9-4436-a39a-9bfbe77db7e5)

Now with the **CircleShape** component added you can see some details about it on the inspector. To configure it we will change the **Radius** to **"50"** and the **Color** to **"255, 0, 0"** *(red)*. We will also change the position of the entity to **"100, 100"** using the component **Transform**.

![player-start](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/3e3eedf5-e018-488b-b610-5cf1b0a317d1)

Don't hesitate to add some other components to your entity to make it look like what you want.

### Components

here is the list of all the components you can add to your entity:

- [CircleShape](#circleshape)
- [Transform](#transform)
- [Drawable](#drawable)
- [RigidBody](#rigidbody)
- [Script](#script)
- [Controllable](#controllable)

Now we will take few seconds to register the settings of our new **Tag Player** entity as a [Prefab](#what-is-a-prefab) to be able to use it later.

## What is a prefab

A **prefab** is a template of an entity that you can use later in your project.

To create a prefab you first need to create an entity and configure it like you want. Then you have to click on the button **Add Prefab** on the top right of the **Inspector**.

![inspector-player](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/b7bf85b0-353b-4601-a956-1d9d15d3e52b)
![register-prefab](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/dac2ef30-d178-4339-b278-93ec8be675f1)

To load a prefab you just have to click on the other button of the **Inspector** *(down arrow)*. **Caution** if you load a prefab you will lose all the changes you have made on your entity.

When you have created a prefab you can use it in your project by exploring the **AssetExpolrer**.

![asset-explorer](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/4b04189e-22c7-484b-ae1c-b98946a1f613)

To find the prefab you have created you just have to click on the **assets** folder and then you will see new folders, click on **prefabs**. You should see your prefab here.

then drag and drop your prefab on the **Scene** to use it.

If your **AssetExplorer** have some problems *(as follow)* to refresh you can click on the button **Refresh** on the top left of the **AssetExplorer**.

![problem-assetsexplorer](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/57baad7c-fede-4842-9509-a017099d6513)

When you have successfully find your prefab you can now drag it to the **Scene** to use it if you want to add another entity to your scene as player 2 for example.

![drag](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/1315ff0a-fbfc-46ed-82cc-a43a11173a86)

## How to add a script to your entity

Now we will see something more interesting, how to add a script to your entity.

This is the main feature of the editor, it allows you to add some scripts to your entity to make it move, shoot, or do whatever you want.

To add a script to your entity you first need to create a script component if you don't know how to add a new component [add a component](#how-to-configure-your-entity).

Then you have to add in one of the section provided by the **Inspector** a path to your script.

you inspector should looks like this:

![script-component](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/52143429-d749-4d75-b182-775494cbc22a)

Then with your favorite text editor or ide you can open a new the script name **"player.lua"** and start to write some code.

```lua
function update(e)
    local transform = getComponentTransform(e)

    transform.position.x = transform.position.x + 1
end

-- we can also add other functions that will be called by the engine

-- function start(e)
-- when the entity is created
-- end

-- function onCollision(e, other)
-- when we want to handle collision and add event on collision
-- end

-- function updateServer(e)
-- when we want to update the entity on the server
-- end

-- function destroy(e)
-- when we want to destroy the entity
-- end

```

When you have finished to write your script you can save it and go back to the editor.

Reload the AssetExplorer by clicking on the button **Refresh** on the top left of the **AssetExplorer**.

And then your entity should move like this:

![script](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/150100bc-c05c-4434-84c3-e02324d1406e)

Here is a template file of a script for an entity

```lua
-- Fill your copyright notice in copyrightNotice.txt

-- r-type - starSpawner.lua
-- Created by
-- Thu Jan 11 10:33:56 2024

-- @brief This function will be called when your entity is instantiated
-- @param e The entity that was just created
function onStart(e)

end

-- @brief This function will be called when the entity is destroyed
-- @param e The entity that is being destroyed
function onDestroy(e)

end

-----------------------------------------------------------------------------------
-- Update functions
-- These functions will be called every frame
-----------------------------------------------------------------------------------

-- @brief This function will be called every frame
-- @param e The entity that is being updated
function update(e)

end

-- @brief This function will be called every frame on the server
-- @param e The entity that is being updated
function updateServer(e)

end

-----------------------------------------------------------------------------------
-- Other functions
-- These functions will be called when certain events happen
-----------------------------------------------------------------------------------

-- @brief This function will be called when the entity collides with another entity
-- @param e The entity that is being updated
-- @param other The entity that was collided with
function onCollision(e, other)

end

-- @brief This function will be called when a triggerEvent is called
-- @param event The event that was triggered
function onEvent(event)

end

-- @brief This function will be called when a client presses a key (and it's send from client)
-- with networkSendInputToServer function.
-- @param e The entity that is being updated
-- @param input The input that was pressed
function onClientInput(e, input)

end
```

### Going further with script

Now that you know how to add a script to your entity you can go further and add some more complex script to your entity.

Someting to know that is really important is that you can't use all the lua library in your script, you can only use the library provided by the engine.

Another important thing is that you can get some components of your entity to use them in your script.

Here is the list of all the components you can get in your script:

- [Transform](#transform)
- [Drawable](#drawable)
- [RigidBody](#rigidbody)
- [Script](#script)
- [Controllable](#controllable)

Fill free to add some other functions to your script to make it look like what you want and avoid coding all the logic of your game in the **update** function.

## All Components

### CircleShape

The **CircleShape** component is a component that allows you to draw a circle on your entity.

### Transform

The **Transform** component is a component that allows you to change the position, rotation and scale of your entity.

You can also get the position, rotation and scale of your entity in your script.

```lua

function update(e)
    local transform = getComponentTransform(e)

    print(transform.position.x) -- print the x position of the entity
    print(transform.position.y) -- print the y position of the entity
    print(transform.scale.x) -- print the x scale of the entity
    print(transform.scale.y) -- print the y scale of the entity
    print(transform.rotation.x) -- print the x rotation of the entity
    print(transform.rotation.y) -- print the y rotation of the entity
end

```

### Drawable

The **Drawable** component is a component that allows you to set the sprite of your entity.

You can get a lot of information about the sprite of your entity in your script.

```lua
function update(e)
    local drawable = getComponentDrawable(e)

    print(drawable.floatRect.left) -- print the left position of the sprite
    print(drawable.floatRect.top) -- print the top position of the sprite
    print(drawable.floatRect.width) -- print the width of the sprite
    print(drawable.floatRect.height) -- print the height of the sprite

    print(drawable.frameDuration) -- print the frame duration of the sprite
    print(drawable.frameCount) -- print the frame count of the sprite
    print(drawable.leftDecal) -- print the current frame of the sprite
    print(drawable.startPosition) -- print the start position of the sprite
    print(drawable.isAnimated) -- print if the sprite is animated
    print(drawable.autoPlay) -- print if the sprite is autoPlay
    print(drawable.currentFrame) -- print the current frame of the sprite

    local time = getElapsedTimeAnimation(e)

    print(time) -- print the time since the script is loaded

    restartClockAnimation(e) -- restart the clock of the script

end

```

### RigidBody

The **RigidBody** component is a component that allows you to set the physic of your entity.

You can get a lot of information about the physic of your entity in your script.

```lua
function update(e)

    local rigidBody = getComponentRigidBody(e)

    print(rigidBody.velocity.x) -- print the x velocity of the entity
    print(rigidBody.velocity.y) -- print the y velocity of the entity

    print(rigidBody.acceleration.x) -- print the x acceleration of the entity
    print(rigidBody.acceleration.y) -- print the y acceleration of the entity

    print(rigidBody.mass) -- print the mass of the entity
    print(rigidBody.useGravity) -- print if the entity use gravity
    print(rigidBody.isKinematic) -- print if the entity is kinematic

```

### Script

The **Script** component is a component that allows you to add a script to your entity.

You can get one information about the script of your entity.
Thanks to this component you can also restart the clock of your script or get the time since the script is loaded.

```lua

function update(e)
    local time = getElapsedTimeScript(e)

    print(time) -- print the time since the script is loaded

    restartClockScript(e) -- restart the clock of the script
end
```

### Controllable

The **Controllable** component is a component that allows you to control your entity with the keyboard.

Thanks to this component you can keybind some keys to make your entity move.

For example if you want to move an Entity with the **Z**, **Q**, **S**, **D** keys you can do it like this:

- You will first set the **Controllable** component to your entity, then you will set the **keyUp** to **Z**, **keyLeft** to **Q**, **keyDown** to **S** and **keyRight** to **D**.

- Then you will create a script component and add it to your entity.

If you code your scipt as follow and then add it to you **entity** and just before you added to it a component **Controllable** keybinds will be automatically set.

The script will look like this:

```lua

function update(e)
    local transform = getComponentTransform(e)
    local cameraSize = getCameraSize()

     ---- handle movement ----
    if getInput(e, "moveUp") then
        if transform.position.y - 1 > 0 then
            transform.position.y = transform.position.y - 1
        end
    end
    if getInput(e, "moveDown") then
        if transform.position.y + 1 < cameraSize.y then
            transform.position.y = transform.position.y + 1
        end
    end
    if getInput(e, "moveLeft") then
        if transform.position.x - 1 > 0 then
            transform.position.x = transform.position.x - 1
        end
    end
    if getInput(e, "moveRight") then
        if transform.position.x + 1 < cameraSize.x then
            transform.position.x = transform.position.x + 1
        end
    end
end

```

### Text

The **Text** component allow you to display some text.

You can set the content of this one to change it.

```lua
function update(e)
    setText("I don't like potatoes ;(")
end
```

## Usefull Functions

### Getters

#### getComponentTransform

```lua
    -- Basically all entities have their own Transform component by default
    -- Permise lua to get the content of the transform component
    getComponentTransform(e)
```

#### getComponentRigidBody

```lua
    -- Permise lua to get the content of the rigidbody component
    getComponentRigidBody(e)
```

#### getComponentText

```lua
    -- Permise lua to get the content of the text component
    getComponentText(e)
```

#### getComponentDrawable

```lua
    -- Permise lua to get the content of the drawable component
    getComponentDrawable(e)
```

#### getCameraSize

```lua
    -- Permise lua to get the content of the camera
    getCameraSize()
```

#### getInput

```lua
    -- Permise lua to get an input form the game, you first have to pass the entity and then the key of the input
    if getInput(e, "moveDown") then

    end
```

### clocks

#### restartClockAnimation

```lua
    -- Permise lua to restart the clock of the animation
    restartClockAnimation(e)
```

#### getElapsedTimeAnimation

````lua
    -- Permise lua to get the time since the script is loaded for animation
    getElapsedTimeAnimation(e)
````

#### restartClockScript

```lua
    -- Permise lua to restart the clock of the script
    restartClockScript(e)
```

#### getElapsedTimeScript

```lua
    -- Permise lua to get the time since the script is loaded for script
    getElapsedTimeScript(e)
```

#### restartClockIAControllable

```lua
    -- Permise lua to restart the clock of the IAControllable
    restartClockIAControllable(e)
```

#### getElapsedTimeIAControllable

```lua
    -- Permise lua to get the time since the script is loaded for IAControllable
    getElapsedTimeIAControllable(e)
```

### Others functions

#### triggerEvent

```lua
    -- Permise lua to trigger an event, the string passed in parameter will be the name of the event
    triggerEvent("event")
```

#### destroyEntity

``` lua
    -- Permise lua to destroy an entity, that will call the function onDestroy of the script of the entity destroyed
    destroyEntity(e)
```

#### addPrefab

```lua
    -- Permise lua to add a prefab to the scene, the string passed in parameter will be the name of the prefab
    addPrefab("prefab")
```

#### playSound

```lua
    -- Permise lua to play a sound, the string passed in parameter will be the name of the sound
    playSound("sound")
```

## Project Settings

You can change some settings by exploring the right bottom corner of the editor as follow :

project-settings.png
![script](https://github.com/Sinan-Karakaya/R-Type/assets/34922832/150100bc-c05c-4434-84c3-e02324d1406e)

## Some shortcuts

- **Ctrl + S** : Save a scene
- **Ctrl + L** : Load a scene
- **Ctrl + D** : Set a default scene
- **Ctrl + P** : Pause/Unpause the runtime
