# actual for version 0.8

# Features overview
You should try Director if you want to:
* Easily manage [Tagger](https://github.com/fantasycalendar/FoundryVTT-Tagger)'s tags on your token/tiles
* Create and run [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer)-based effects (e.g. using [JB2A](https://www.patreon.com/JB2A/posts)) without code
* Have your actions like toggling tiles or running [Monk](https://github.com/ironmonk88/monks-active-tiles)'s triggers organized instead of on-scene buttons.
* Bind these actions/effect with hook events

Demo: https://www.youtube.com/watch?v=dvVQD84-wpE

# Main concepts
## Sequences
The best place to understand, what is sequence, is [Sequencer's Wiki](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki). Director provides the visual editor for it.

### Useful tips
* By default, sequences are global, but you can move it into scene's data by the "In scene" toggle.
* You can copy a one-line call or a full code of a sequence using the buttons on the right of the sequence's selector.
* Renaming, deleting, export, or duplication are available under the "Edit" button.
* Some arguments can use variables with other type. E.g. position also accepts "token" variables.
* "Expression" variables are suitable for any argument type. Just use JavaScript like you have `() =>` before it. You also can refer to other variables by name.
* Variables are accessible inside "code" arguments, e.g. for `thenDo`
* You can reorder sections using drag'n'drop (Handles are on the left with "move" icon)
* In addition to built-in Sequencer's sections, Director has [TokenMagicFX](https://github.com/Feu-Secret/Tokenmagic) integration. It's pretty basic, but useful.


## Actions
![image](https://user-images.githubusercontent.com/426007/182159428-ff19c46e-8d2b-4511-9a31-f8482275e790.png)
![image](https://user-images.githubusercontent.com/426007/182160069-f9467910-a533-4f13-8df0-e6c017fc3cb2.png)
There are two types of actions:

### Simple
A simple action has some set of targets (tokens or tiles) and an action, like toggle visibility or killing. You can perform that action by the "play" button. Or just select targets by another one.
A little more complicated case has a sequence as an action. As an additional argument, you can choose a variable that will be overridden by the action's target(s). If there are more than one target, the sequence will be called for each target (if a target input isn't blank/"no targets" or this action ignores targets at all)

[![simple-actions](https://user-images.githubusercontent.com/426007/179398068-6ad28653-b0cb-438f-9115-1ac5a66d1ba1.gif)](https://user-images.githubusercontent.com/426007/179398071-10fe3d70-b885-496a-bb72-89a9ff5e3310.mp4)

### Hook-driven
This type of actions can be fired not only manually, but also by a hook. They will be explained later. But the main deal here is if action should play sequence, the hook target will override the selected variable and also adds a new one, `hookData` with hook arguments that can be used inside "expression" or "code" arguments.

[![hookdata-demo](https://user-images.githubusercontent.com/426007/179399854-627b285e-ebd5-4b0d-9ee9-16efd2f75348.gif)](https://user-images.githubusercontent.com/426007/179399857-7b0da86d-3b9c-475b-89d3-a1e966608d59.mp4)

### Tips
* You can use actions either only for selecting groups of tokens/tiles or for firing actions like "play sequence"/"stop effect" ignoring targets argument.
* Actions are stored in a scene's data, so you can copy them between scenes using export/import feature.
* You can reorder actions using drag'n'drop
* If you have a complex MATT trigger, you can call it from an action instead of having `on click` tile on the scene.

## Hooks
Director's hooks are wrappers around Foundry's Hooks system. There are two main additions: targets filter (like in actions) and `test` function. You can use "generic" hooks and write your own trigger condition. Property `args` contains the list of original hook's arguments.

With `onTokenProperty` & `onActorProperty` you can use "data path" like for `getProperty` like `attributes.hp.value`. Roots for these paths are `token.data` and `actor.data.data` respectively. Under the hood, it uses the same `hookData.prevData` property to compare.

Others are just shortcuts for comparing hp and coordinates.

Very important point: hook's target is always a token, even for `updateActor`. It enables using hooks for starting sequences. But there is the known bug: if you have 2+ tokens linked to one actor (e.g. a bunch of goblins) and kills them all, your `onHit`/`onDeath` hooks will be fired for every token even if they don't match the filter. I hope, I'll figure out ho to fix it.


https://user-images.githubusercontent.com/426007/179399883-4ca8e6b6-d830-4e99-bc8b-d2d59dd8f445.mp4 (gif is too big for github=( )

### Tips
* You can use `console.log` in hook's `test` or sequences "expression"/"code" arguments for debugging `hookData`
* "Generic" hooks can be used for dynamic conditions like "lost more than half hp" or "change of 3rd-party modules flag"
* Hooks are stored in a scene's data, so you can copy them between scenes using export/import feature.

# Selection Tab
This tab's purpose is mostly about managing tags. It shows your selected tokens/tiles with some info, useful buttons and assigned tags. There is an important panel with "mutual" tags, that contains the intersection of tags on selected items. You can add/delete tags in that field, and it will be applied to every selected object.

[![assign-tags](https://user-images.githubusercontent.com/426007/179397341-379d2c76-ef35-4632-b9dd-5d06903e9da7.gif)](https://user-images.githubusercontent.com/426007/179397503-19a079c6-4421-42ee-b051-3562655dbe15.mp4)
[![selection-tricks](https://user-images.githubusercontent.com/426007/179397398-4f11c440-00ab-4e9b-89cb-a1662059254b.gif)](https://user-images.githubusercontent.com/426007/179397640-305e27d7-12f5-4d3f-9af2-a9522348c7db.mp4)

# Hooks Tab
Despite the tricky nature of hooks, this tab is pretty straightforward. Hit the "add" button, name it, choose event, objects filter and finally enable the hook. Enabled hooks will be installed on scene load (or on click on the toggle) and uninstalled on scene changing. If you want to debug hooks without binding it with action, just open the console, it has a quite informative output.

<details>
  <summary>Available events</summary>

* **onHit** -- current hp.value is lower than previous. Diff is greater than `threshold` [updateActor]
* **onHeal** -- current hp.value is greater than previous. Diff is greater than `threshold` [updateActor]
* **onDeath** -- current hp.value is zero [updateActor]
* **onMove** -- updates has "x", "y" or "elevation" property [updateToken]
* **onTokenProperty** -- current `property` value is greater than previous. Diff is greater than `threshold` [updateToken]
* **onActorProperty** -- current `property` value is greater than previous. Diff is greater than `threshold` [updateActor]
* **onTokenPropertyProc** -- current `property` value is greater than previous. Diff is greater than `threshold`% [updateToken]
* **onActorPropertyProc** -- current `property` value is greater than previous. Diff is greater than `threshold`% [updateActor]
* **onUpdateToken** -- `test` expression is `true` [updateToken]
* **onUpdateActor** -- `test` expression is `true`  [updateActor]
* **setInterval** -- It calls `test` every `interval` milliseconds. You can use dynamic interval, e.g. `(Math.floor(Math.random() * 5) + 1)*1000` for random delay each time.


* **onCeAdd** -- On add Convenient Effect
* **onCeDelete** -- On remove Convenient Effect
</details>

https://user-images.githubusercontent.com/426007/179400085-c8d28464-320d-473d-a1c5-4e6dbc846f4c.mp4

# Actions Tab
This tab should be your control panel for the scene. You can normally CRUD your actions, reorder or fire them. 

<details>
  <summary>Available targets (the same as for hooks). The list is long, but self-explanatory.</summary>

* All Controlled
* Random Controlled
* First Controlled
* Last Controlled
* All Targets
* Random Target
* First Target
* Last Target
* Id or Name
* All Tokens
* All Tiles
* Tagger
* Hook
</details>
<details>
  <summary>Available action types</summary>

- Execute a trigger [requires MATT]
- Toggle visibility
- Hide
- Show
- Kill [only for tokens]
- Revive [only for tokens]
- Play a sequence (args: sequence, overridden variable)
- Stop Sequencer's effects, docs [here](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#end-effects)
    - All on the scene
    - From sequence (choose sequence)
    - By name (effect name)
    - By object
    - By target
    - By source
</details>

[![seq-targets](https://user-images.githubusercontent.com/426007/179399922-64baf048-10b3-49f2-980f-cdc130f19433.gif)](https://user-images.githubusercontent.com/426007/179399925-9cc85618-1412-4718-b5f8-80fd9099dfe5.mp4)

# Sequences Tab
This is the most control-filled tab, but most of its work is related to the Sequencer.

Current status of Sequencer's support:
<details>
  <summary>Effects</summary>

### Generic Methods
- [x] Wait Until Finished
- [x] Async
- [x] Repeats
- [x] Play if
- [x] Delay
- [x] Fade In
- [x] Fade Out
- [x] Duration
- [x] Opacity
- [x] Start Time
- [x] Start Time Percentage
- [x] End Time
- [x] End Time Percentage
- [x] Time Range
- [x] Locally
- [ ] For Users
### Effect Methods
- [ ] Base folder
- [x] File
- [x] From
- [x] At location
- [x] Attach To
- [x] Rotate Towards
- [x] Stretch To
- [x] Move Towards
- [x] Move Speed
- [x] Snap to Grid
- [x] Offset
- [x] Sprite Offset
- [x] Zero Sprite Rotation
- [x] Persist
- [x] No Loop
- [x] Extra End Duration
- [x] Origin
- [x] Name
- [x] Private
- [x] Missed
- [ ] Add override
- [ ] Set mustache
- [x] Size (partially)
- [x] Scale
- [x] Scale In
- [x] Scale Out
- [x] Scale To Object
- [x] Anchor (partially)
- [x] Sprite Anchor (partially)
- [x] Center
- [x] Mirror
- [x] Randomize mirror
- [x] Rotate
- [x] Rotate In
- [x] Rotate Out
- [x] Random rotation
- [x] Playback rate
- [x] Below tokens
- [x] Below tiles
- [x] Above lighting
- [x] Z-Index
- [x] Animate Property
- [x] Loop Property
- [ ] Filter
- [x] Tint (without picker)
- [x] Screen Space
- [x] Screen Space Above UI
- [x] Screen Space Position
- [x] Screen Space Anchor
- [ ] Screen Space Scale
- [x] Text (fill + fontSize)
- [x] XRay
- [x] Mask
</details>

<details>
  <summary>Animation</summary>

### Generic Methods
- [x] Wait Until Finished
- [x] Async
- [x] Repeats
- [x] Play if
- [x] Delay
- [x] Opacity
- [x] Fade In
- [x] Fade Out
- [x] Duration
- [x] Volume
- [x] Fade In Audio
- [x] Audio Out Audio
### Animation Methods
- [x] On
- [x] Move Towards
- [x] Move Speed
- [x] Rotate Towards
- [x] Teleport To
- [x] Offset
- [x] Closest Square
- [x] Snap to Grid
- [x] Rotate
- [x] Rotate In
- [x] Rotate Out
- [x] Tint
- [x] Hide
- [x] Show
</details>

<details>
  <summary>Sound</summary>

### Generic Methods
- [x] Wait Until Finished
- [x] Async
- [x] Repeats
- [x] Play if
- [x] Delay
- [x] Duration
- [x] Volume
- [x] Fade In Audio
- [x] Audio Out Audio
- [x] Start Time
- [x] Start Time Percentage
- [x] End Time
- [x] End Time Percentage
- [x] Time Range
- [x] Locally
- [ ] For Users
### Sound methods
- [ ] Base folder
- [x] File
- [ ] Add override
- [ ] Set mustache
</details>

Also, there are some custom sections and modifiers. They are independent of the Director module, so you can use exported code without it.
* Toggle visibility, Show, Hide. With set `fadeDuration` it's animated (for 0.8 this arg isn't supported in code export)
* Kill, Revive.
* End Effects. It's wrapper for Sequencer's `endEffects` function.

And from built-in integrations:
* Toggle/Add/Remove TokenMagic filter
* Set/Clear FxMaster weather effect
* Toggle/Add/Remove Convenient Effect

Some things, that can be unintuitive:
## Variables
The main purpose of the "variables" feature is keeping reference of manually picked position from different sections. But also, it's a good way to keep your delays or other timings in one place. In addition, variables enables overriding from actions. It can be useful if you want to play the same sequences in different cases with different sets of targets.
If there is any variable with suitable type, hash bang sign near the argument field will be dark cyan. It means that you can click on it and input will become a variable selector. This mode is indicated by "@" sign.

Argument & variable types:
<details>
  <summary>position</summary>

options:
* First Controlled
* Last Controlled
* First Target
* Last Target
* Manual
* Fixed
* Tagger

suitable variable types:
* position
* token
* tile
* expression
</details>
<details>
  <summary>offset</summary>

suitable variable types:
* offset
* size
* position
* expression
</details>
<details>
  <summary>size</summary>

suitable variable types:
* offset
* size
* position
* expression
</details>
<details>
  <summary>placeable</summary>

suitable variable types:
* placeable
* token
* tile
* expression
</details>
<details>
  <summary>token</summary>

options:
* First Controlled
* Last Controlled
* First Target
* Last Target
* Tagger
* Id or Name

suitable variable types:
* token
* expression
</details>
<details>
  <summary>tile</summary>

options:
* First Controlled
* Last Controlled
* Tagger
* Id or Name

suitable variable types:
* tile
* expression
</details>
<details>
  <summary>Other types</summary>

* **bool** var_types: ["bool", "expression"]
* **effect_file** var_types: ["effect_file", "expression"]
* **sound_file** var_types: ["sound_file", "expression"]
* **int** var_types: ["int", "expression"]
* **float** var_types: ["float", "int", "expression"]
* **macro** var_types: ["macro", "string", "expression"]
* **string** var_types: ["string", "expression"]
* **color** var_types: ["string", "color", "expression"]
* **code** var_types: ["code", "string", "expression"]
* **expression** var_types: ["expression"]
* **token-magic** var_types: ["token-magic", "string", "expression"]
</details>

## Preload
This button started [preloading](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader) for the selected sequence. It preloads for you and the clients in parallel.

## Stop persists
This button calls `Sequencer.EffectManager.endEffects({origin: "sequenceId"})`.

[![seq-wall](https://user-images.githubusercontent.com/426007/179400027-7e61c46c-0dc5-4b0c-98d5-5ac52b7d9183.gif)](https://user-images.githubusercontent.com/426007/179400039-db676838-57da-43e9-8124-5273ce59cb96.mp4)

[![itemmacro](https://user-images.githubusercontent.com/426007/179598791-f091c8e4-819b-4327-ac3f-2fdacb8f1ad7.gif)](https://user-images.githubusercontent.com/426007/179598872-d3bc96ee-94b1-4b70-be46-6ac479e6628b.mp4)

# Import Tab
You can drop files right on the drop area, or click it and choose files through file dialog. Files will be parsed and Director will suggest buttons to import entities. Hooks, actions and "in scene" sequences will be imported into the current scene. **Please don't import the same entities more than one time.** 
[![import-demo](https://user-images.githubusercontent.com/426007/179399707-4fc8d38c-4b4d-495a-b7b8-688b525c4e31.gif)](https://user-images.githubusercontent.com/426007/179399709-57337185-acf3-401c-82e7-f1a0ebdb558a.mp4)


