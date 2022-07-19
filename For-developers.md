# Sequences API
```js
await Director.playSequence("%Sequence name%", {"%variable%": "%value%"})
```
Playing a sequence by name. You are also able to specify overrides for sequence's variables

```js
await Director.getSequence("%Sequence name%", {"%variable%": "%value%"})
```
Returns native Sequencer's sequence.
```js
Director.findSequence("%Sequence name%")
```
Returns [Director's sequence](https://github.com/averrin/director/blob/master/src/modules/Sequencer.js#L8) instance.

# Extension API
You can find the example here: https://github.com/averrin/director/blob/master/src/modules/Integrations.js#L8

```js
Director.addSection()
```
```js
Director.addModifier()
```
```js
Director.addArgSpec()
```

