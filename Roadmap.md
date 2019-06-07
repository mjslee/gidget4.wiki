## Backend Roadmap
To be written...

## Frontend Roadmap

### Views
- [ ] Users
  - [ ] Authentication
  - [ ] Google
  - [ ] GitHub
  - [ ] Facebook
- [ ] Registration
- [ ] Account Settings
  - [ ] Delete Account
- [ ] Badges/Achievements
- [ ] Teachers
  - [ ] Students
    - [ ] Add
    - [ ] Remove
    - [ ] Details
    - [ ] List
  - [ ] Classroom


### Game Components
- [ ] Game (`@/components/Gidget/Game`)
  - [x] Step Handling
  - [ ] Error Handling
  - [ ] Success Handling
  - [x] Reference Reassignment on State Restoration
  - [ ] Prettify
  - [ ] Tutorial
- [x] World (`@/components/Gidget/World.vue`)
  - [ ] Tile Position popup
  - [x] Reactive Object Positioning
- [x] Object (`@/components/Gidget/Object.vue`)
  - [x] Display Object Sprite
  - [x] Overhead Label
  - [x] Scale
  - [ ] Animations
  - [ ] Facial Expressions
- [ ] Tile (`@/components/Gidget/Tile.vue`)
  - [x] Display Tile Sprite
  - [ ] Tile Selection
- [ ] Inspector (`@/components/Gidget/Inspector.vue`)
  - [x] Object Icon
  - [x] Display Props with Value component
  - [ ] Prettify
- [ ] Code Editor (`@/components/Gidget/Code.vue`)
  - [x] Syntax Highlighting
  - [x] Active/Next Line Indicators (Needs refactoring)
  - [ ] Breakpoints
  - [ ] Variable Popovers
  - [ ] Prettify
- [ ] Dialogue (`@/components/Gidget/Dialogue.vue`)
  - [x] Previous and Next buttons
  - [x] Message Repeat Counter
  - [ ] Glow on new message
  - [ ] Value and Popovers for mentioned objects/variables
- [ ] Goals (`@/components/Gidget/Goals.vue`)
  - [x] Syntax Highlighting
  - [ ] Validation from Vuex store (`@/store/code.js`)
- [ ] Controls (`@/components/Gidget/Controls.vue`)
  - [ ] Explanation Button and functionality
  - [x] Run/Stop Toggle and Reset button
  - [x] Step Counter
  - [ ] Prettify (including slider)
- [ ] Value (`@/components/Gidget/Value.vue`)
  - [x] Arrays
  - [x] Primitives
  - [x] Syntax Highlighting
  - [ ] Popover on Click
  - [ ] Value Result from State
- [ ] Popover (`@/components/Gidget/Popover.vue`)
  - [ ] Variable Description
  - [ ] Examples
  - [ ] Live Examples
- [ ] Logger
  - [ ] Webhooks
  
### Game Engine

- [x] World (`@/assets/gidget/game/gidget-world.js`)
  - [x] World Initialization
  - [x] Messages
  - [x] Objects
    - [x] Creation/Addition
    - [x] Mixins
    - [x] Retrieval/Get
    - [x] Removal
    - [x] Grabbing/Dropping
    - [x] Movement
    - [x] Walk Path Calc
    - [x] Boundaries (with scale calculation)
    - [x] Collision Detection
    - [x] Say messages
    - [x] Exporting
- [x] Object (`@/assets/gidget/game/gidget-object.js`)
  - [x] Object Initialization
  - [x] Step walking
  - [x] Grabbing/Dropping
- [ ] Game (`@/assets/gidget/game/gidget-game.js`)
  - [x] State Creation/Restoration
  - [x] Script Evaluation using js-stepper (with imports)
  - [x] Stepping
  - [ ] Step Explaining

### Language Tools
- [x] JS-Injector (`@/assets/gidget/lang/js-injector.js`)
  - [x] Parse script with Esprima
  - [x] Inject step/debug callbacks into user script
  - [x] Inject collection callbacks into user script
  - [x] Getter for all identifiers in user script
- [x] JS-Stepper (`@/assets/gidget/lang/js-stepper`)
  - [x] Getter for data from evaluated code
  - [x] Object `__spy__`ing
  - [x] Entering/exiting `__scope__`
  - [x] `__collect__` data
  - [x] Code evaluation
  - [x] Code stepping
  - [x] Error callback