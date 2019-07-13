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
Various callback methods exist to respond to events such as game ticks and
object collisions.

  * `onCollision(obj)` -- called when our object collides with another
  * `onTick()` -- called per game tick; a game tick is a step


### Asynchronous Methods

Some methods will need to perform timed or long running tasks, like visual
animations. If the task needs to run longer than the wait time between game
ticks, then the next task will run before ours finishes. This situation is
referred to as a [race
condition](https://stackoverflow.com/questions/34510/what-is-a-race-condition).
We can delay the next game tick from running before our task has completed by
making our method asynchronous.

```javascript
const obj = {
   func2() {
    // Run the Gidget dance transition/animation for 5 seconds
    Gidget.tempModify('transition', 'dance', 5000)

    // Say 'Hello!'
    Gidget.say({ text: 'Hello!' })
  },

  async func1() {
    // Notice the 'async' declaration and 'await' expression
    await Gidget.tempModify('transition', 'dance', 5000)

    // Blah-blah
    Gidget.say({ text: 'Hello!' })
  },
}

/* a video should be created to portray this */

// pseudo-output with synchronous function
func2():
  (dance transition starts
    (Gidget says: Hello!)  // its said before the transition is over
      ... wait 5 seconds ...
    dance transition ends)
}

// pseudo-output with async function
async func1():
  (wait for (dance transition starts
    ... wait 5 seconds ...
    dance transition ends))
  (Gidget says: Hello!)
```

[Read more about async functions.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)



## Expose Object
While object methods are all great and dandy within the object, the player will
not be able to access the method.

For a player to have access to a method we'll need to expose it.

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
      return this.object.meow()
    }
  }
}
```

Notice how inside of the exposed object we must use `this.object` to call the
`meow` method, whereas when outside of the exposed object we can call `meow` as
a method of `this`.

Now the player can make the cat use the `meow` method from the object by
calling the exposed `sayMeow` method.

```javascript
// sayMeow is exposed to the player
Cat.sayMeow()

// meow is not exposed to the player
Cat.meow()  // -> error
```



# Gidget Mixins
Mixins are overrides for objects. Mixins should be written in a generic fashion
so that they can be applied to any object.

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
    if (typeof this.meow === 'function') {
      this.meow()
    }
  },
     
  /**
   * Callback Method -- Randomly move when a collision with our object occurs.
   *
   * 'this' is our object
   * 'obj' is the object that was collided with
   */
  async onCollision(obj) {
    await this.randomlyMove()
  },

  /**
   * Asynchronous Custom Method -- Randomly move to any tile.
   */
  async randomlyMove() {
    const x = _.random(this.world.size)
    const y = _.random(this.world.size)

    // Wait for long-running walk task to complete
    await this.walk(x, y)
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
