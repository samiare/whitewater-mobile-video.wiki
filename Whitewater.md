# Arguments

```javascript
var video = new Whitewater(canvas, source [, options]);
```

Argument | Type | Description
-------- | :--: | -----------
`canvas` | `element` | A reference to the `<canvas>` element that will serve as the player.
`source` | `string` | A path to the video source.
`options` | `object` (optional) | An object of key/value pairs containing [player options](#options).


## Options

Option | Type | Default | Description
------ | :--: | :-----: | -----------
`loop` | `bool` | `false` | If set to `true`, the video will start over from the beginning when it reaches the end.
`autoplay` | `bool` | `false` | If set to `true`, the video will automatically play once it's assets are loaded.
`controls` | `bool`/`element` | `false` | When set to `true`, clicking on the `<canvas>` will play/pause the video. Optionally, `controls` can be set to an `HTML` element to use that element as the play/pause control.
`speed` | `float` (between `0.0` and `1.0`) | `1.0` | Allows you to slow the video down by the given amount (`0.5` = half speed).


# Methods

Method | Description
------ | -----------
`play()` | Starts or resumes playback.
`pause()` | Pauses the video.
`playpause()` | Plays the video if it is paused and playable. Pauses the video if it is playing.
`stop()` | Stops and resets the video to frame 0.

These methods are also added to the `<canvas>` element upon initialization ([details](Canvas Element)).


___

# Members

Attribute | Type | Description
--------- | :--: | -----------
`canvas` | `object` | The `<canvas>` element that this instance is attached to.
`currentFrame` | `int` | The current frame.
`maxTime` | `string` | A timestamp representing the total length of the video of the format `"mm:ss.milliseconds"`. (Ex. "02:12.345")
`progress` | `float` | Percentage of video elapsed.
`secondsElapsed` | `float` | Number of seconds elapsed.
`state` | `string` | The state of the video represented by one of `"loading"`, `"ready"`, `"playing"`, `"paused"` or `"ended"`, explained [below](#possible-states).
`timestamp` | `string` | A timestamp representing current position of the video of the format `"mm:ss.milliseconds"`. (Ex. "02:12.345")


## Possible `state`s:

* `"loading"`: The video is initializing and not ready to play.
* `"ready"`: The video is stopped and ready to play.
* `"playing"`: The video is playing.
* `"paused"`: The video is paused.
* `"ended"`: The video has reached the end and has not looped back to the beginning.

## Class Attributes

`Whitewater()` has one class attribute, used to check support on the user's system. It is not necessary to run this check on your own since each instance performs this check on initialization, but the attribute is provided for convenience.

Method | Type | Description
------ | :--: | -----------
`Whitewater.supported` | `bool` | Value is `true` if the browser supports `Whitewater()` and `false` otherwise.
