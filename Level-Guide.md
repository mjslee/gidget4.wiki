## Level Object
Gidget Levels are [JSON Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON).

As a frustration warning, JSON is **VERY** strict. Make sure to use quotes
(`"`) and not apostrophes (`'`) to surround your strings. The last object in an
array must not have a comma (`,`). These little things will frustrate you.

It's good practice to validate your JSON code to check for errors. A good
online validator is [JSONLint](https://jsonlint.com/).


## Level Object Breakdown

Below is an example level that includes the objects: `Gidget` and `Puppy`.
`Gidget` contains a mixin named `Player` that provides exposed methods and
properties for the player to programatically interact with, such as movement
methods. 
```json
{
  "code": "Gidget.right()\nGidget.left()",
  "size": 4,

  "tiles": [
    {
      "type": "dirt",
      "position": { "x": 1, "y": 2 }
    }
  ],

  "objects": [
    {
      "type": "Gidget",
      "mixins": [ "Player" ],
      "position": { "x": 1, "y": 1 }
    },
    {
      "type": "Puppy",
      "mixins": [ ],
      "position": { "x": 1, "y": 1 }
    }
  ],

  "goals": [
    {
      "assert": "equal",
      "arguments": [
        "Gidget.position",
        { "x": 0, "y": 1 }
      ]
    }
  ],

  "dialogue": [
    {
      "text": "# Hello\nThis is the first message."
    },
    {
      "text": "This is the second message, with a left chat head!",
      "leftImage": "gidget.png"
    }
  ]
}
```

### The `code` key (string)
The `code` key represents the initial value that fills the in-game code editor.

##### New Lines
New lines are represented as this `\n` character.

##### Indentation
New lines that require indentation should be indented with two spaces

For example, a function with **improper** indentation:
```javascript
// Improper indentation because there is no indentation on the new line.
{ code: "function example() {\nreturn true;\n}" }
                              ^ missing indentation

// The above code will displayed in the in-game code editor as...
function example() {
return true;
}
```

And now, a function with **proper** indentation:
```javascript
{ code: "function example() {\n  return true;\n}" }
                               ^^
// becomes...
function example() {
  return true;
}
```


### The `size` key (number)
The `size` key represents the size of the world diagonally.
Meaning the columns and rows count will be equal to `size`.


### The `tiles` key (array[object])
Tiles are purely cosmetic. The game engine has no idea that they exist, however
the UI knows and will place the specified tile type in the specified position.
Tile positions not set will default to `grass`.

Each tile is its own object and can include the following keys:
  * type (string)
    * `grass`
    * `dirt`
  * position (position)

##### Example `tile`
```json
{
  "type": "dirt",
  "position": { "x": 1, "y": 2 }
}
```


### The `objects` key (array[object])
Objects are sometimes referred to as `GidgetObject` as to not use the
ECMAScript keyword.

Each object may contain the following keys:
  * type (string)
    * `Gidget`
    * `Puppy`
    * [How to create Gidget Objects](#)
  * mixins (array[string])
    * `Player`
    * [How to create Gidget Mixins](#)
  * position (position)

##### Example `object`
```json
{
  "type": "Gidget",
  "mixins": [ "Player" ],
  "position": { "x": 1, "y": 1 }
}
```


### The `goals` key (array[object])
Goals are simply [assertions](https://nodejs.org/api/assert.html).
Each goal requires an `assert` key and `arguments` to run the assertion against.

Each goal object may contain the following keys:
  * assert (string)
      * `equal`
      * [How to create assertions](#)
  * arguments (array[any])

```json
{
  "assert": "equal",
  "arguments": [
    "Gidget.position",
    { "x": 0, "y": 1 }
  ]
}
```


### The `dialogue` key (array[object])
Dialogue objects must contain a `text` key for the text to be displayed in the
in-game dialogue box.

Each goal object may contain the following keys:
  * text (string)
  * leftImage (string) -- Left-side chat head
  * rightImage (string) -- Right-side chat head

```json
{
  "dialogue": [
    {
      "text": "# Hello\nThis is the first message."
    },
    {
      "text": "This is the second message, with a left chat head!",
      "leftImage": "gidget.png",
      "rightImage": "goop-monster.png"
    }
  ]
}
```
