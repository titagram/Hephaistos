> Three.js r187 · Addons / Curves · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GrannyKnot.html.md) · [API online](https://threejs.org/docs/pages/GrannyKnot.html)

*Inheritance: Curve →*

<a id="GrannyKnot"></a>

# GrannyKnot

A Granny Knot curve.

<a id="Import"></a>

## Import

GrannyKnot is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GrannyKnot } from 'three/addons/curves/CurveExtras.js';
```

<a id="Constructor"></a>

## Constructor

### new GrannyKnot()

<a id="Methods"></a>

## Methods

<a id="getPoint"></a>

### .getPoint( t : number, optionalTarget : Vector3 ) : Vector3

This method returns a vector in 3D space for the given interpolation factor.

**t**

A interpolation factor representing a position on the curve. Must be in the range `[0,1]`.

**optionalTarget**

The optional target vector the result is written to.

**Overrides:** [Curve#getPoint](Curve.md#getPoint)

**Returns:** The position on the curve.

<a id="Source"></a>

## Source

[examples/jsm/curves/CurveExtras.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/curves/CurveExtras.js)
