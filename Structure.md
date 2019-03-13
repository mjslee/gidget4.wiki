## World
The Gidget World is the engine that powers the game board. The world contains Objects and Tiles.

## Objects
Objects in Gidget are blocks placed in the world that can be interacted with. Objects contain game logic that run on different events, such as `onCreate`, `onUse`, `onCollision`, `onGrab`, `onMove`, and `onDrop`.

### Creating an Object
To create a new object, start by creating a new file in `./assets/game/objects/`. Name the file the same as the object's name, for example: `cat.js`.

```js
# cat.js
export default {
  image: '/sprites/cat.png',

  onCollision(obj) {
    // 'obj' is the object that collided with us
	// when hit by Gidget, walk me to a random point in the world
	if (obj.name === "Gidget") {
		let x = Math.floor(Math.random() * this.world.size);
		let y = Math.floor(Math.random() * this.world.size);
		this.walk(...[x, y, 100]);  // 100 is the interval to walk at
	}

	// if the object that hits us is not Gidget then remove myself
	else {
		this.remove();
	}
  }
}
```

Next, add the class to `./assets/game/objects/_import.js` so that it can be imported when used by the object creator.

### Object Code Location
Object default logic exists in `./assets/game/gidget-object.js` and its visual representation exists in `./components/Game/GidgetObject.vue`.

## Tiles
Tiles are purely cosmetic and should never be used to run actions.

Visual representation of tiles exists in `./components/Game/GidgetTile.vue`.
