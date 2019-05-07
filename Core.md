The Gidget game itself consists of four separate pieces:
- Each **Gidget Object** provides its own game logic.
- The **Gidget Engine** provides core functionality for objects.
- The **Gidget Interface** is a graphical representation of the engine's state.
- The **Gidget Game** connects the engine and [stepper](#).

## Gidget Object
Gidget Objects provide their own game logic through the use of [custom
objects](#) and [mixins](#).

#### Files
- `@/assets/gidget/game/gidget-object.js`
- `@/assets/gidget/game/objects/*.js`
- `@/assets/gidget/game/mixins/*.js`

#### Object Methods
- `object.say(messages: Array[GidgetMessage])`: Make object say messages.
- `object.move(x: Number, y: Number)`: Move object to a specific tile.
- `object.walk(x: Number, y: Number, milliseconds: Number)`: Walk object to a
  specific tile in the specified time.
- `object.grab(id_or_name)`: Add an existing object to the `object.grabbed` array.
- `object.drop(id_or_name)`: Remove an object from the `object.grabbed` array.
- `object.remove()`: Remove the object from the world.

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


## Gidget Game

The `gidget-game` is the bridge between the interface and the engine. The interface
should call methods from `gidget-game` rather than directly from `gidget-engine`.

`gidget-game` will initialize its own instances of the engine (world) and the
[stepper](#). It then will create all `gidget-object`s that are passed to `gidget-game`.
Created `gidget-object`s can then be imported into the steppers code evaluation.

Saving of game state belongs to `gidget-game`.

#### Files
- [`@/assets/gidget/game/gidget-game.js`](https://github.com/mjslee/gidget4/blob/game/frontend/assets/gidget/game/gidget-game.js)
- [`@/assets/gidget/game/gidget-goal.js`](https://github.com/mjslee/gidget4/blob/game/frontend/assets/gidget/game/gidget-goal.js)
