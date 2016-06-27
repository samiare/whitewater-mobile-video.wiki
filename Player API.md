# Methods

## `play()`

Starts playback from frame 0 or continues from current frame.

## `pause()`

Pauses the video.

## `playpause()`

Plays the video if it is paused and playable. Pauses the video if it is playing.

## `stop()`

Stops the video and resets it to frame 0.


# Properties

Attribute | Type | Description
--------- | :--: | -----------
`canvas` | `object` | The `<canvas>` element that this instance is attached to.
`currentFrame` | `int` | The current frame.
`maxTime` | `string` | A timestamp representing the total length of the video of the format `"mm:ss.milliseconds"`. (Ex. "02:12.345")
`progress` | `float` | Percentage of video elapsed.
`secondsElapsed` | `float` | Number of seconds elapsed.
`state` | `string` | The state of the video represented by one of `"loading"`, `"ready"`, `"playing"`, `"paused"` or `"ended"`, explained [below](#possible-states).
`timestamp` | `string` | A timestamp representing current position of the video of the format `"mm:ss.milliseconds"`. (Ex. "02:12.345")


## Possible values of `state`:

`"loading"`: The video is initializing and not ready to play.  
`"ready"`: The video is stopped and ready to play.  
`"playing"`: The video is playing.  
`"paused"`: The video is paused.  
`"ended"`: The video has reached the end and has not looped back to the beginning.
