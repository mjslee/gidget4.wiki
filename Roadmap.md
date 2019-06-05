### Backend Roadmap
To be written...

### Frontend Roadmap

#### Views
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


#### Game Components
- [ ] Game
  - [x] Step Handling
  - [ ] Error Handling
  - [ ] Success Handling
  - [x] Reference Reassignment on State Restoration
  - [ ] Prettify
  - [ ] Tutorial
- [x] World
  - [ ] Tile Position popup
  - [x] Reactive Object Positioning
- [x] Object (`@/components/Gidget/Object.vue`)
  - [x] Display Object Sprite
  - [x] Overhead Label
  - [x] Scale
  - [ ] Animations
- [ ] Tile (`@/components/Gidget/Tile.vue`)
  - [x] Display Tile Sprite
  - [ ] Tile Selection
- [ ] Inspector
  - [x] Object Icon
  - [x] Display Props with Value component
  - [ ] Prettify
- [ ] Code Editor (`@/components/Gidget/Code.vue`)
  - [x] Syntax Highlighting
  - [x] Active/Next Line Indicators (Needs refactoring)
  - [ ] Breakpoints
  - [ ] Variable Popovers
  - [ ] Prettify
- [ ] Dialogue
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
- [ ] Popover (`@/components/Gidget/Popover.vue`)
  - [ ] Variable Description
  - [ ] Examples
  - [ ] Live Examples
