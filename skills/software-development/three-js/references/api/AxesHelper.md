> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AxesHelper.html.md) · [API online](https://threejs.org/docs/pages/AxesHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="AxesHelper"></a>

# AxesHelper

An axis object to visualize the 3 axes in a simple way. The X axis is red. The Y axis is green. The Z axis is blue.

## Code Example

```js
const axesHelper = new THREE.AxesHelper( 5 );
scene.add( axesHelper );
```

<a id="Constructor"></a>

## Constructor

### new AxesHelper( size : number )

Constructs a new axes helper.

**size**

Size of the lines representing the axes.

Default is `1`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

<a id="setColors"></a>

### .setColors( xAxisColor : number | Color | string, yAxisColor : number | Color | string, zAxisColor : number | Color | string ) : AxesHelper

Defines the colors of the axes helper.

**xAxisColor**

The color for the x axis.

**yAxisColor**

The color for the y axis.

**zAxisColor**

The color for the z axis.

**Returns:** A reference to this axes helper.

<a id="Source"></a>

## Source

[src/helpers/AxesHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/AxesHelper.js)
