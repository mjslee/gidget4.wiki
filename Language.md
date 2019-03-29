## Initial Research

Gidget 4 should support ECMAScript 6, Python 3.x, and a custom "Gidget" language.  
Languages should be supported inside of the client's browser rather than on a server.

### ECMAScript
**Contenders:**
  * [JS-Interpreter](https://github.com/NeilFraser/JS-Interpreter), sandboxed javascript interpreter
    * [Google's use of JS-Interpreter for Blocky](https://developers.google.com/blockly/guides/app-integration/running-javascript)
    + Step debugging implemented
    + Line debugging implemented
    - **Cons:** Slow, only supports ES5, `let` and `const` do not exist
  * In browser: [yield](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) with generators
    - Will always be considered unsafe
    - Step debugging most likely will have to be faked
    + Line debugging is possible though


### Python
**Contenders:**
  * [Skulpt](http://www.skulpt.org/), Python interpreter inside browser
    - Seemingly stuck at Python 2.6, although basic Python 3.x syntax is compatible
    - No interactive debugger, no step debugging
  * [Brython](https://brython.info/), developed to replace JavaScript
    + Python 3
    - [Built-in debugging](https://www.brython.info/static_doc/en/test.html) (Won't work for our use case)
    - Very slow


### GidgetScript
Should be compatible with Gidget 3's language.