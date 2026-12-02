> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Clock.html.md) · [API online](https://threejs.org/docs/pages/Clock.html)

<a id="Clock"></a>

# Clock

Class for keeping track of time.

<a id="Constructor"></a>

## Constructor

### new Clock( autoStart : boolean )

Constructs a new clock.

**autoStart**

Whether to automatically start the clock when `getDelta()` is called for the first time.

Default is `true`.

**Deprecated:** since r183.

<a id="Properties"></a>

## Properties

<a id="autoStart"></a>

### .autoStart : boolean

If set to `true`, the clock starts automatically when `getDelta()` is called for the first time.

Default is `true`.

<a id="elapsedTime"></a>

### .elapsedTime : number

Keeps track of the total time that the clock has been running.

Default is `0`.

<a id="oldTime"></a>

### .oldTime : number

Holds the time at which the clock's `start()`, `getElapsedTime()` or `getDelta()` methods were last called.

Default is `0`.

<a id="running"></a>

### .running : boolean

Whether the clock is running or not.

Default is `false`.

<a id="startTime"></a>

### .startTime : number

Holds the time at which the clock's `start()` method was last called.

Default is `0`.

<a id="Methods"></a>

## Methods

<a id="getDelta"></a>

### .getDelta() : number

Returns the delta time in seconds.

**Returns:** The delta time.

<a id="getElapsedTime"></a>

### .getElapsedTime() : number

Returns the elapsed time in seconds.

**Returns:** The elapsed time.

### .start()

Starts the clock. When `autoStart` is set to `true`, the method is automatically called by the class.

### .stop()

Stops the clock.

<a id="Source"></a>

## Source

[src/core/Clock.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/Clock.js)
