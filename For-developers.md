# Sequences API
```
Director.playSequence("%Sequence name%", {"%variable%": "%value%"})
```
Playing a sequence by name. You are also able to specify overrides for sequence's variables

```
Director.getSequence("%Sequence name%", {"%variable%": "%value%"})
```
Returns native Sequencer's sequence.
```
Director.findSequence("%Sequence name%")
```
Returns [Director's sequence](https://github.com/averrin/director/blob/master/src/modules/Sequencer.js#L8) instance.