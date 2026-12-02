> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TubePainter.html.md) · [API online](https://threejs.org/docs/pages/TubePainter.html)

<a id="TubePainter"></a>

# TubePainter

This module can be used to paint tube-like meshes along a sequence of points. This module is used in a XR painter demo.

## Code Example

```js
const painter = new TubePainter();
scene.add( painter.mesh );
```

<a id="Import"></a>

## Import

TubePainter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TubePainter } from 'three/addons/misc/TubePainter.js';
```

<a id="Constructor"></a>

## Constructor

### new TubePainter()

<a id="Properties"></a>

## Properties

<a id="mesh"></a>

### .mesh : Mesh

The "painted" tube mesh. Must be added to the scene.

<a id="Methods"></a>

## Methods

<a id="lineTo"></a>

### .lineTo( position : Vector3 )

Draw a stroke from the current position to the given one. This method extends the tube while drawing with the XR controllers.

**position**

The destination position.

<a id="moveTo"></a>

### .moveTo( position : Vector3 )

Moves the current painting position to the given value.

**position**

The new painting position.

<a id="setColor"></a>

### .setColor( color : Color )

Sets the color of newly rendered tube segments.

**color**

The color.

<a id="setSize"></a>

### .setSize( size : number )

Sets the size of newly rendered tube segments.

**size**

The size.

### .update()

Updates the internal geometry buffers so the new painted segments are rendered.

<a id="Source"></a>

## Source

[examples/jsm/misc/TubePainter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/TubePainter.js)
