The Gidget game itself consists of four separate pieces:
- Each **Gidget Object** provides its own game logic.
- The **Gidget Engine** provides core functionality for objects.
- The **Gidget Interface** is a graphical representation of the engine's state.
- The **Gidget Game** connects the engine, goals, and [stepper](#).

## Gidget Object
Gidget Objects provide their own game logic through the use of [custom
objects](#) and [mixins](#).

#### Files
- `@/assets/gidget/game/gidget-object.js`
- `@/assets/gidget/game/objects/*.js`
- `@/assets/gidget/game/mixins/*.js`

##### Custom Objects
[How to create a custom object.](#)

##### Mixins
[How to create a mixin.](#)


## Gidget Engine
The engine is the object store and provides useful functionality for objects to
use. The engine handles: movement pathing, adding objects, removing objects,
moving objects, objects saying messages, and collision detection.

#### Files
- [`@/assets/gidget/game/gidget-world.js`](https://github.com/mjslee/gidget4/blob/game/frontend/assets/gidget/game/gidget-world.js)

#### Callbacks
Since Vue watches the array that contains the game's objects, callbacks that
deal with an object's existance and properties (Added, Moved, Removed) will not
be needed.
- `world.onObjectAdded(obj: GidgetObject)`: Called when object is added to the world.
- `world.onObjectMoved(obj: GidgetObject)`: Called when an object is moved in the world.
- `world.onObjectRemoved(obj: GidgetObject)`: Called when an object is removed from the world.
- `world.onObjectSay(messages: Array[GidgetMessage])`: Called when an object says a message.


## Gidget Interface
The interface is solely for representing the current engine state's object
positions. For Gidget, we will use [Vue components](https://vuejs.org/).

Interface components should not directly access the game engine or modify
objects. If you must, you are doing something very wrong.

[View Interface Components.](#)
