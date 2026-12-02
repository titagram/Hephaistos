> Three.js r187 · Core / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GridHelper.html.md) · [API online](https://threejs.org/docs/pages/GridHelper.html)

*Inheritance: EventDispatcher → Object3D → Line → LineSegments →*

<a id="GridHelper"></a>

# GridHelper

The helper is an object to define grids. Grids are two-dimensional arrays of lines.

## Code Example

```js
const size = 10;
const divisions = 10;
const gridHelper = new THREE.GridHelper( size, divisions );
scene.add( gridHelper );
```

<a id="Constructor"></a>

## Constructor

### new GridHelper( size : number, divisions : number, color1 : number | Color | string, color2 : number | Color | string )

Constructs a new grid helper.

**size**

The size of the grid.

Default is `10`.

**divisions**

The number of divisions across the grid.

Default is `10`.

**color1**

The color of the center line.

Default is `0x444444`.

**color2**

The color of the lines of the grid.

Default is `0x888888`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [LineSegments#dispose](https://threejs.org/docs/pages/LineSegments.html#dispose)

<a id="Source"></a>

## Source

[src/helpers/GridHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/helpers/GridHelper.js)
