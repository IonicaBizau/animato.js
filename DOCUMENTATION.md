## Documentation

You can see below the API reference of this module.

### `Animato(from, to, time, step, complete)` <sup><small><kbd>function</kbd></small></sup>

Creates a new `Animato` instance.

Usage:

```js
Animato({...}).to({...}).duration(1000).step(function (c) {
 ...
}).start(function () {
 ...
});

Animato({
   from: {...}
 , to: {...}
 , duration: 1000
 , step: function () {...}
 , complete: function () {...}
})
```

#### Params
- **Object** `from`: The source object.
- **Object** `to`: The target object.
- **Number** `time`: The animation duration (milliseconds).
- **Function** `step`: The step function.
- **Function** `complete`: The complete function.

#### Return
- **Animato** The `Animato` instance.

### `to(to)` <sup><small><kbd>function</kbd></small></sup>

Sets the target object.

#### Params
- **Object** `to`: The target object.

#### Return
- **Animato** The `Animato` instance.

### `duration(duration)` <sup><small><kbd>function</kbd></small></sup>

Sets the animation duration.

#### Params
- **Number** `duration`: The animation duration (milliseconds).

#### Return
- **Animato** The `Animato` instance.

### `step(fn)` <sup><small><kbd>function</kbd></small></sup>

Sets the step function. This function will be called every time when the animation changes.

#### Params
- **Function** `fn`: The step function.

#### Return
- **Animato** The `Animato` instance.

### `complete(fn)` <sup><small><kbd>function</kbd></small></sup>

Sets the complete function. This function will be called when the animation is done.

#### Params
- **Function** `fn`: The complete function.

#### Return
- **Animato** The `Animato` instance.

### `start(fn)` <sup><small><kbd>function</kbd></small></sup>

Starts the animation.

#### Params
- **Function** `fn`: The complete function.

#### Return
- **Animato.Frames** The `Animato.Frames` instance.

### `Frames(from, to, count)` <sup><small><kbd>function</kbd></small></sup>

Generate frames for two given objects (source and target).

#### Params
- **Object** `from`: The source object.
- **Object** `to`: The target object.
- **Number** `count`: How many frames to generate.

#### Return
- **Frames** The `Animato.Frames` instance.

### `toArray()` <sup><small><kbd>function</kbd></small></sup>

Builts the array of frames.

#### Return
- **Array** The frames array.

### `step(fn)` <sup><small><kbd>function</kbd></small></sup>

Sets the step function. This function will be called every time when the animation changes.

#### Params
- **Function** `fn`: The step function.

#### Return
- **Animato** The `Animato` instance.

### `duration(duration)` <sup><small><kbd>function</kbd></small></sup>

Sets the animation duration.

#### Params
- **Number** `duration`: The animation duration (milliseconds).

#### Return
- **Animato** The `Animato` instance.

### `start(fn)` <sup><small><kbd>function</kbd></small></sup>

Starts the animation.

#### Params
- **Function** `fn`: The complete function.

#### Return
- **Animato.Frames** The `Animato.Frames` instance.

