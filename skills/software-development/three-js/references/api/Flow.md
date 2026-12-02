> Three.js r187 · Addons / Modifiers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Flow.html.md) · [API online](https://threejs.org/docs/pages/Flow.html)

<a id="Flow"></a>

# Flow

A modifier for making meshes bend around curves.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `CurveModifierGPU.js`.

<a id="Import"></a>

## Import

Flow is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Flow } from 'three/addons/modifiers/CurveModifier.js';
```

<a id="Constructor"></a>

## Constructor

### new Flow( mesh : Mesh, numberOfCurves : number )

Constructs a new Flow instance.

**mesh**

The mesh to clone and modify to bend around the curve.

**numberOfCurves**

The amount of space that should preallocated for additional curves.

Default is `1`.

<a id="Classes"></a>

## Classes

[Flow](Flow.md)

<a id="Methods"></a>

## Methods

<a id="moveAlongCurve"></a>

### .moveAlongCurve( amount : number )

Moves the mesh along the curve.

**amount**

The offset.

<a id="updateCurve"></a>

### .updateCurve( index : number, curve : Curve )

Updates the curve for the given curve index.

**index**

The curve index.

**curve**

The curve that should be used to bend the mesh.

<a id="Source"></a>

## Source

[examples/jsm/modifiers/CurveModifier.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/modifiers/CurveModifier.js)
