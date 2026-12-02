> Three.js r187 · Core / Core · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Timer.html.md) · [API online](https://threejs.org/docs/pages/Timer.html)

<a id="Timer"></a>

# Timer

This class is an alternative to [Clock](Clock.md) with a different API design and behavior. The goal is to avoid the conceptual flaws that became apparent in `Clock` over time.

*   `Timer` has an `update()` method that updates its internal state. That makes it possible to call `getDelta()` and `getElapsed()` multiple times per simulation step without getting different values.
*   The class can make use of the Page Visibility API to avoid large time delta values when the app is inactive (e.g. tab switched or browser hidden).

## Code Example

```js
const timer = new Timer();
timer.connect( document ); // use Page Visibility API
```

<a id="Constructor"></a>

## Constructor

### new Timer()

Constructs a new timer.

<a id="Methods"></a>

## Methods

<a id="connect"></a>

### .connect( document : Document )

Connect the timer to the given document.Calling this method is not mandatory to use the timer but enables the usage of the Page Visibility API to avoid large time delta values.

**document**

The document.

### .disconnect()

Disconnects the timer from the DOM and also disables the usage of the Page Visibility API.

### .dispose()

Can be used to free all internal resources. Usually called when the timer instance isn't required anymore.

<a id="getDelta"></a>

### .getDelta() : number

Returns the time delta in seconds.

**Returns:** The time delta in second.

<a id="getElapsed"></a>

### .getElapsed() : number

Returns the elapsed time in seconds.

**Returns:** The elapsed time in second.

<a id="getTimescale"></a>

### .getTimescale() : number

Returns the timescale.

**Returns:** The timescale.

<a id="reset"></a>

### .reset() : Timer

Resets the time computation for the current simulation step.

**Returns:** A reference to this timer.

<a id="setTimescale"></a>

### .setTimescale( timescale : number ) : Timer

Sets the given timescale which scale the time delta computation in `update()`.

**timescale**

The timescale to set.

**Returns:** A reference to this timer.

<a id="update"></a>

### .update( timestamp : number ) : Timer

Updates the internal state of the timer. This method should be called once per simulation step and before you perform queries against the timer (e.g. via `getDelta()`).

**timestamp**

The current time in milliseconds. Can be obtained from the `requestAnimationFrame` callback argument. If not provided, the current time will be determined with `performance.now`.

**Returns:** A reference to this timer.

<a id="Source"></a>

## Source

[src/core/Timer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/core/Timer.js)
