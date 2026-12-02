> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VolumeSlice.html.md) · [API online](https://threejs.org/docs/pages/VolumeSlice.html)

<a id="VolumeSlice"></a>

# VolumeSlice

This class has been made to hold a slice of a volume data.

<a id="Import"></a>

## Import

VolumeSlice is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VolumeSlice } from 'three/addons/misc/VolumeSlice.js';
```

<a id="Constructor"></a>

## Constructor

### new VolumeSlice( volume : Volume, index : number, axis : 'x' | 'y' | 'z' )

Constructs a new volume slice.

**volume**

The associated volume.

**index**

The index of the slice.

Default is `0`.

**axis**

For now only 'x', 'y' or 'z' but later it will change to a normal vector.

Default is `'z'`.

See:

*   [Volume](Volume.md)

<a id="Properties"></a>

## Properties

<a id="axis"></a>

### .axis : 'x' | 'y' | 'z'

The normal axis.

<a id="canvas"></a>

### .canvas : HTMLCanvasElement

The final canvas used for the texture.

<a id="canvasBuffer"></a>

### .canvasBuffer : HTMLCanvasElement

The intermediary canvas used to paint the data.

<a id="ctx"></a>

### .ctx : CanvasRenderingContext2D

The rendering context of the canvas.

<a id="ctxBuffer"></a>

### .ctxBuffer : CanvasRenderingContext2D

The rendering context of the canvas buffer,

<a id="geometryNeedsUpdate"></a>

### .geometryNeedsUpdate : boolean

If set to `true`, `updateGeometry()` will be triggered at the next repaint.

Default is `true`.

<a id="iLength"></a>

### .iLength : number

Width of slice in the original coordinate system, corresponds to the width of the buffer canvas.

Default is `0`.

<a id="index"></a>

### .index : number

The index of the slice, if changed, will automatically call updateGeometry at the next repaint.

Default is `0`.

<a id="jLength"></a>

### .jLength : number

Height of slice in the original coordinate system, corresponds to the height of the buffer canvas.

Default is `0`.

<a id="mesh"></a>

### .mesh : Mesh

The mesh ready to get used in the scene.

<a id="sliceAccess"></a>

### .sliceAccess : function

Function that allow the slice to access right data.

See:

*   [Volume#extractPerpendicularPlane](Volume.md#extractPerpendicularPlane)

<a id="volume"></a>

### .volume : Volume

The associated volume.

<a id="Methods"></a>

## Methods

### .repaint()

Refresh the texture and the geometry if geometryNeedsUpdate is set to `true`.

<a id="updateGeometry"></a>

### .updateGeometry()

Refresh the geometry according to axis and index.

See:

*   [Volume#extractPerpendicularPlane](Volume.md#extractPerpendicularPlane)

<a id="Source"></a>

## Source

[examples/jsm/misc/VolumeSlice.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/VolumeSlice.js)
