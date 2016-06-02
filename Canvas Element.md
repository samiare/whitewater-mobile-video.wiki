# Functions

Upon initialization of a `Whitewater()` instance, the `<canvas>` element inherits the following functions.

```html
<canvas id="video"></canvas>

<script>
    var canvas = document.getElementById('video');
    var source = 'path/to/video/';
    var video = new Whitewater(canvas, source);
    
    canvas.play(); // equivalent to video.play()
</script>
```

_For a list of supported functionality, see [Whitewater - Methods](Whitewater#methods)._

# Events

These events are exposed on the `<canvas>` element.

Event | Fires…
----- | ------
`whitewaterload` | …once all assets have loaded.
`whitewaterplay` | …when the video starts playback or continues from a paused state.
`whitewaterpause` | …when the video becomes paused.
`whitewaterloop` | …when the video reaches the end and loops.
`whitewaterend` | …when the video ends, either from the video reaching the end (with `loop` set to `false`) or when `stop()` is called.
`whitewaterprogressupdate` | …continuously during playback (once per `requestAnimationFrame()` call).

Each event exposes a snapshot of `Whitewater()`'s [public members](Whitewater#members) as attributes of its `detail` property.

```javascript
video.addEventListener('whitewaterpause', function(event) {
    console.log(event.detail);
    /* {
	    video: Whitewater, // a reference to this instance of Whitewater
	    currentFrame: 55,
	    progress: 32.353,
	    secondElapsed: 2.291,
	    state: "paused",
	    timestamp: "00:02.291"
	} */
}, false);
```

# Attributes

Attribute | Description
--------- | -----------
`data-state` | The state of the video represented by one of `"loading"`, `"ready"`, `"playing"`, `"paused"` or `"ended"`, explained [here](Whitewater#possible-states).
