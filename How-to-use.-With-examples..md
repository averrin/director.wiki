# Features overview
You should try Director if you want to:
* Easily manage [Tagger](https://github.com/fantasycalendar/FoundryVTT-Tagger)'s tags on your token/tiles
* Create and run [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer)-based effects (e.g. using JB2A) without code
* Have your actions like toggling tiles or running [Monk](https://github.com/ironmonk88/monks-active-tiles)'s triggers organized instead of on-scene buttons.
* Bind these actions/effect with hook events

Demo: https://www.youtube.com/watch?v=dvVQD84-wpE

# Main concepts
## Sequences
The best place to understand, what is sequence, is [Sequencer's Wiki](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki). Director provides the visual editor for it.

%video example here%

### Useful tips
* By default, sequences are global, but you can move it into scene's data by the "In scene" toggle.
* You can copy a one-line call or a full code of a sequence using the buttons on the right of the sequence's selector.
* Renaming, deleting, export, or duplication are available under the "Edit" button.
* Some arguments can use variables with other type. E.g. position also accepts "token" variables.
* "Expression" variables are suitable for any argument type. Just use JavaScript like you have `() =>` before it. You also can refer to other variables by name.
* Variables are accessible inside "code" arguments, e.g. for `thenDo`
* You can reorder sections using drag'n'drop (Handles are on the left with "move" icon)
* In addition to built-in Sequencer's sections, Director has TokenMagicFX integration. It's pretty basic, but useful.

## Actions
There are two types of actions:

### Simple
A simple action has some set of targets (tokens or tiles) and an action, like toggle visibility or killing. You can perform that action by the "play" button. Or just select targets by another one.
A little more complicated case has a sequence as an action. As an additional argument, you can choose a variable that will be overridden by the action's target(s). If there are more than one target, the sequence will be called for each target.

%example%

### Hook-driven
This type of actions can be fired not only manually, but also by a hook. They will be explained later. But the main deal here is if action should play sequence, the hook target will override the selected variable and also adds a new one, `hookData` with hook arguments that can be used inside "expression" or "code" arguments.

%example with hookData%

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

### Tips
* You can use `console.log` in hook's `test` or sequences "expression"/"code" arguments for debugging `hookData`
* "Generic" hooks can be used for dynamic conditions like "lost more than half hp" or "change of 3rd-party modules flag"
* Hooks are stored in a scene's data, so you can copy them between scenes using export/import feature.

# Selection Tab
This tab's purpose is mostly about managing tags. It shows your selected tokens/tiles with some info, useful buttons and assigned tags. There is an important panel with "mutual" tags, that contains the intersection of tags on selected items. You can add/delete tags in that field, and it will be applied to every selected object.

# Hooks Tab
Despite the tricky nature of hooks, this tab is pretty straightforward. Hit the "add" button, name it, choose event, objects filter and finally enable the hook. Enabled hooks will be installed on scene load (or on click on the toggle) and uninstalled on scene changing. If you want to debug hooks without binding it with action, just open the console, it has a quite informative output.

Available events:
* **onHit** -- current hp.value is lower than previous. Diff is greater than `threshold` [updateActor]
* **onHeal** -- current hp.value is greater than previous. Diff is greater than `threshold` [updateActor]
* **onDeath** -- current hp.value is zero [updateActor]
* **onMove** -- updates has "x", "y" or "elevation" property [updateToken]
* **onTokenProperty** -- current `property` value is greater than previous. Diff is greater than `threshold` [updateToken]
* **onActorProperty** -- current `property` value is greater than previous. Diff is greater than `threshold` [updateActor]
* **onUpdateToken** -- `test` expression is `true` [updateToken]
* **onUpdateActor** -- `test` expression is `true`  [updateActor]


# Actions Tab
This tab should be your control panel for the scene. You can normally CRUD your actions, reorder or fire them. 

Available targets (the same as for hooks). The list is long, but self-explanatory.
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

Available actions:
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

# Sequences Tab
# Import Tab

# Step-by-step example