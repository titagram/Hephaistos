> Three.js r187 · Addons / Curves · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DecoratedTorusKnot5c.html.md) · [API online](https://threejs.org/docs/pages/DecoratedTorusKnot5c.html)

*Inheritance: Curve →*

<a id="DecoratedTorusKnot5c"></a>

# DecoratedTorusKnot5c

A Decorated Torus Knot 5c.

<a id="Import"></a>

## Import

DecoratedTorusKnot5c is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DecoratedTorusKnot5c } from 'three/addons/curves/CurveExtras.js';
```

<a id="Constructor"></a>

## Constructor

### new DecoratedTorusKnot5c( scale : number )

Constructs a new Decorated Torus Knot 5c.

**scale**

The curve's scale.

Default is `40`.

<a id="Properties"></a>

## Properties

<a id="scale"></a>

### .scale : number

The curve's scale.

Default is `40`.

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
