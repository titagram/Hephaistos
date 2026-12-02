> Three.js r187 · Addons / Curves · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NURBSSurface.html.md) · [API online](https://threejs.org/docs/pages/NURBSSurface.html)

<a id="NURBSSurface"></a>

# NURBSSurface

This class represents a NURBS surface.

Implementation is based on `(x, y [, z=0 [, w=1]])` control points with `w=weight`.

<a id="Import"></a>

## Import

NURBSSurface is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { NURBSSurface } from 'three/addons/curves/NURBSSurface.js';
```

<a id="Constructor"></a>

## Constructor

### new NURBSSurface( degree1 : number, degree2 : number, knots1 : Array.<number>, knots2 : Array.<number>, controlPoints : Array.<Array.<(Vector2|Vector3|Vector4)>> )

Constructs a new NURBS surface.

**degree1**

The first NURBS degree.

**degree2**

The second NURBS degree.

**knots1**

The first knots as a flat array of numbers.

**knots2**

The second knots as a flat array of numbers.

**controlPoints**

An array^2 holding control points.

<a id="Properties"></a>

## Properties

<a id="controlPoints"></a>

### .controlPoints : Array.<Array.<(Vector2|Vector3|Vector4)>>

An array holding arrays of control points.

<a id="degree1"></a>

### .degree1 : number

The first NURBS degree.

<a id="degree2"></a>

### .degree2 : number

The second NURBS degree.

<a id="knots1"></a>

### .knots1 : Array.<number>

The first knots as a flat array of numbers.

<a id="knots2"></a>

### .knots2 : Array.<number>

The second knots as a flat array of numbers.

<a id="Methods"></a>

## Methods

<a id="getPoint"></a>

### .getPoint( t1 : number, t2 : number, target : Vector3 )

This method returns a vector in 3D space for the given interpolation factor. This vector lies on the NURBS surface.

**t1**

The first interpolation factor representing the `u` position on the surface. Must be in the range `[0,1]`.

**t2**

The second interpolation factor representing the `v` position on the surface. Must be in the range `[0,1]`.

**target**

The target vector the result is written to.

<a id="Source"></a>

## Source

[examples/jsm/curves/NURBSSurface.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/curves/NURBSSurface.js)
