> Three.js r187 · Addons / Curves · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TrefoilPolynomialKnot.html.md) · [API online](https://threejs.org/docs/pages/TrefoilPolynomialKnot.html)

*Inheritance: Curve →*

<a id="TrefoilPolynomialKnot"></a>

# TrefoilPolynomialKnot

A Trefoil Polynomial Knot.

<a id="Import"></a>

## Import

TrefoilPolynomialKnot is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TrefoilPolynomialKnot } from 'three/addons/curves/CurveExtras.js';
```

<a id="Constructor"></a>

## Constructor

### new TrefoilPolynomialKnot( scale : number )

Constructs a new Trefoil Polynomial Knot.

**scale**

The curve's scale.

Default is `10`.

<a id="Properties"></a>

## Properties

<a id="scale"></a>

### .scale : number

The curve's scale.

Default is `10`.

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
