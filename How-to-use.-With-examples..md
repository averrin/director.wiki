# Features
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

## Actions
There are two types of actions:

### Simple
A simple action has some set of targets (tokens or tiles) and an action, like toggle visibility or killing. You can perform that action by the "play" button. Or just select targets by another one.
A little more complicated case has a sequence as an action. As an additional argument, you can choose a variable that will be overridden by the action's target(s). If there are more than one target, the sequence will be called for each target.

%example%

### Hook-driven
This type of actions can be fired not only manually, but also by a hook. They will be explained later. But the main deal here is if action should play sequence, the hook target will override the selected variable and also adds a new one, `hookData` with hook arguments that can be used inside "expression" or "code" arguments.

%example with hookData%

### Tips:
# Features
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

## Actions
There are two types of actions:

### Simple
A simple action has some set of targets (tokens or tiles) and an action, like toggle visibility or killing. You can perform that action by the "play" button. Or just select targets by another one.
A little more complicated case has a sequence as an action. As an additional argument, you can choose a variable that will be overridden by the action's target(s). If there are more than one target, the sequence will be called for each target.

%example%

### Hook-driven
This type of actions can be fired not only manually, but also by a hook. They will be explained later. But the main deal here is if action should play sequence, the hook target will override the selected variable and also adds a new one, `hookData` with hook arguments that can be used inside "expression" or "code" arguments.

%example with hookData%

### Tips:
* with `onTokenProperty` & `onActorProperty` you can use "data path" like for `getProperty` like `attributes.hp.value`. Roots for these paths are `token.data` and `actor.data.data` respectively. Under the hood, it uses the same `hookData.prevData` property to compare.
* "
