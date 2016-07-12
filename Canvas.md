# Events

These events are fired on the `<canvas>` element.

Event | Fires…
----- | ------
`whitewaterload` | …once all assets have loaded.
`whitewaterplay` | …when the video starts playback or continues from a paused state.
`whitewaterpause` | …when the video becomes paused.
`whitewaterloop` | …when the video reaches the end and loops.
`whitewaterend` | …when the video ends, either from the video reaching the end (with `loop` set to `false`) or when `stop()` is called.
`whitewaterprogressupdate` | …continuously during playback (once per `requestAnimationFrame()` call).

The `event.detail` property of each event listener contains a copy of the video's [public properties](Player API#properties).

```javascript
video.addEventListener('whitewaterpause', function(event) {
    console.log(event.detail);
}, false);

...

// Console output
{
    video: Whitewater, // a reference to this instance of Whitewater
    currentFrame: 55,
    progress: 32.353,
    secondElapsed: 2.291,
    state: "paused",
    timestamp: "00:02.291"
}
```

# Data Attributes

Attribute | Description
--------- | -----------
`data-state` | The state of the video represented by one of `"loading"`, `"ready"`, `"playing"`, `"paused"` or `"ended"`, explained [here](Player API#possible-values-of-state).


# Controlling Playback

For the sake of convenience, the `<canvas>` element inherits all of the same [methods](Player API#methods) as each `Whitewater()` instance.

```html
<canvas id="video"></canvas>

<script>
    var canvas = document.getElementById('video');
    var source = 'path/to/video/';
    var video = new Whitewater(canvas, source);
    
    canvas.play(); // equivalent to video.play()
</script>
```
