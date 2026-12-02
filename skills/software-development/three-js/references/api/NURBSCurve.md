> Three.js r187 · Addons / Curves · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NURBSCurve.html.md) · [API online](https://threejs.org/docs/pages/NURBSCurve.html)

*Inheritance: Curve →*

<a id="NURBSCurve"></a>

# NURBSCurve

This class represents a NURBS curve.

Implementation is based on `(x, y [, z=0 [, w=1]])` control points with `w=weight`.

<a id="Import"></a>

## Import

NURBSCurve is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { NURBSCurve } from 'three/addons/curves/NURBSCurve.js';
```

<a id="Constructor"></a>

## Constructor

### new NURBSCurve( degree : number, knots : Array.<number>, controlPoints : Array.<(Vector2|Vector3|Vector4)>, startKnot : number, endKnot : number )

Constructs a new NURBS curve.

**degree**

The NURBS degree.

**knots**

The knots as a flat array of numbers.

**controlPoints**

An array holding control points.

**startKnot**

Index of the start knot into the `knots` array.

**endKnot**

Index of the end knot into the `knots` array.

<a id="Properties"></a>

## Properties

<a id="controlPoints"></a>

### .controlPoints : Array.<Vector4>

An array of control points.

<a id="degree"></a>

### .degree : number

The NURBS degree.

<a id="endKnot"></a>

### .endKnot : number

Index of the end knot into the `knots` array.

<a id="knots"></a>

### .knots : Array.<number>

The knots as a flat array of numbers.

<a id="startKnot"></a>

### .startKnot : number

Index of the start knot into the `knots` array.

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

<a id="getTangent"></a>

### .getTangent( t : number, optionalTarget : Vector3 ) : Vector3

Returns a unit vector tangent for the given interpolation factor.

**t**

The interpolation factor.

**optionalTarget**

The optional target vector the result is written to.

**Overrides:** [Curve#getTangent](Curve.md#getTangent)

**Returns:** The tangent vector.

<a id="Source"></a>

## Source

[examples/jsm/curves/NURBSCurve.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/curves/NURBSCurve.js)
