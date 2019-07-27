In this guide we will be creating a very evasive
[**cat**](https://www.google.com/search?q=cat).



# Gidget Objects
## Create Object
Gidget Objects are essentially [ES modules](https://v8.dev/features/modules),
therefore, we can create a module file named `my-cat.js` in the
`assets/gidget/game/objects/` directory.

```javascript
// my-cat.js
export default {
  name: 'My Cat',
  image: 'cat.png'
}
```


## Import Object
Objects must be imported to the object index before it can be used. The index
is located at `assets/gidget/game/objects/index.js`.

```javascript
// objects/index.js
import Gidget from './gidget'
import MyCat from './my-cat'  // <-- import module

export default {
  Gidget,
  MyCat  // <-- exported from index
}
```


## Object Methods
Just like normal modules (and also objects), our module can contain custom
methods.

Cats meow, right? Let's add a `meow` method to make the cat say 'meow' in
overhead text.

```javascript
// my-cat.js
export default {
  name: 'My Cat',
  image: 'cat.png',

  /**
   * Say meow.
   */
  meow() {
    this.say({ text: 'meow' })
  }
}
```

**Warning:** Be careful with your method names, you could unknowingly override
important methods such as `move`, `walk`, `grab`, `drop`, `create`, `remove`,
or others. Every method name and variable name in
`assets/gidget/game/gidget-object.js` should be avoided. It is a good idea to
use a prefix your properties inside of your object.

### Callback Methods
Various callback methods exist to respond to game events such as ticks and
object collisions.
  * `onCreate()` -- called on game object creation
  * `onRemove()` -- called on game object removal
  * `onGrab(gameObject)` -- called when game object is grabbing another game object
  * `onGrabbed(gameObject)` -- called when game object has been grabbed
  * `onDrop(gameObject)` -- called when game object is dropped another game object
  * `onDropped(gameObject)` -- caled when game object has been dropped
  * `onSay(message)` -- called when game object says
  * `onWalk(path)` -- called when game object walks
  * `onMove(position)` -- called when game object moves
  * `onCollision(gameObject)` -- called when our object collides with another
  * `onTick()` -- called per game tick; a game tick is a step
  * `onGet()` -- called when game object is found



## Expose Properties
While object methods are all great and dandy within the object, the player has
no way of accessing those methods.

For a player to have access to a method we'll need to create a pass-through
function to expose it.

```javascript
// my-cat.js
export default {
  name: 'My Cat',
  image: 'cat.png',

  /**
   * Say meow.
   */
  meow() {
    return this.say({ text: 'meow' })
  },

  /*
   * Exposed properties.
   */
  exposed: {
    /**
     * Expose a 'sayMeow' method that calls the object's 'meow' method.
     * This could also be called 'meow' for simplicity.
     */
    sayMeow() {
      return this.meow()
    }
  }
}
```

Now the player can make the cat use the `meow` method from the object by
calling the exposed `sayMeow` method.

```javascript
// sayMeow is exposed to the player
Cat.sayMeow()

// meow is not exposed to the player
Cat.meow()  // -> error
```

### Getters

To expose a variable property such as `GameObject.uppercaseName`, we must
expose a getter. Native
[getters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)
will not work since they will never be re-evaluated.

The getter functionality can be emulated using the syntax below.
```javascript
export default {
  exposed: {

    /*
     * Native getter.
     * This will NOT work.
     */
    get uppercaseName() {
      return this.name.toUpperCase()
    }

    /*
     * This will work. Notice how the function name is a string literal.
     */
    'get uppercaseName'() {
      return this.name.toUpperCase()
    }
  }
}
```



# Gidget Mixins
Mixins are overrides for objects. Mixins should be written in a generic fashion
so that they can be applied to any game object.

Mixins are set on object creation.


## Create Mixin
Just like objects, mixins are also ES modules. We'll create a module file in
`assets/gidget/game/mixins/` named `evasive.js`.

```javascript
// evasive.js
import _ from 'lodash'  // Utility library


export default {
  /**
   * Callback Method -- Meow on each game tick.
   */
  onTick() {
    // Make sure meow is a function before calling it since we can use this
    // mixin on any object and not just a cat object. It may be unlikely but
    // it is best practice.
    if (typeof this.meow == 'function') {
      this.meow()
    }
  },

  /**
   * Callback Method -- Randomly move when a collision with our object occurs.
   *
   * 'this' is our object
   * 'obj' is the object that was collided with
   */
  onCollision(obj) {
    this.randomlyMove()
  },

  /**
   * Action Method -- Randomly move to any tile.
   */
  randomlyMove() {
    const x = _.random(this.world.size)
    const y = _.random(this.world.size)

    // Wait for long-running walk task to complete
    this.walk(x, y)
  }
}
```

## Import Mixins
Again, like objects, mixins must be imported into the mixin index located at
`assets/gidget/game/mixins/index.js`.

```javascript
// mixins/index.js
import Player from './player'
import Evasive from './evasive'  // <-- the mixin

export default {
  Player,
  Evasive  // <-- exported
}
```

## Mixins Override Properties
The Mixin Properties will override its Object's Properties.
Here's an example that is not related to the cat:

```javascript
// object
export default {
  name: 'MyObject',

  exposed: {
    myWord: 'OBJECT',

    getObjectName() {
      return this.object.name
    },

    methodToOverride() {
      return 'Not cool'
    }
  }
}

// mixin
export default {
  name: 'MyMixin'

  exposed: {
    myOtherWord: 'MIXIN',

    methodToOverride() {
      return 'Cool'
    }
  }
}

// code
MyObject.myWord              // 'OBJECT'
MyObject.myOtherWord         // 'MIXIN'
MyObject.getObjectName()     // 'MyMixin'
MyObject.methodToOverride()  // 'Cool' instead of 'Not cool'
```
