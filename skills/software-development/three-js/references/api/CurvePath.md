> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CurvePath.html.md) · [API online](https://threejs.org/docs/pages/CurvePath.html)

*Inheritance: Curve →*

<a id="CurvePath"></a>

# CurvePath

A base class extending [Curve](Curve.md). `CurvePath` is simply an array of connected curves, but retains the API of a curve.

<a id="Constructor"></a>

## Constructor

### new CurvePath()

Constructs a new curve path.

<a id="Properties"></a>

## Properties

<a id="autoClose"></a>

### .autoClose : boolean

Whether the path should automatically be closed by a line curve.

Default is `false`.

<a id="curves"></a>

### .curves : Array.<Curve>

An array of curves defining the path.

<a id="Methods"></a>

## Methods

<a id="add"></a>

### .add( curve : Curve )

Adds a curve to this curve path.

**curve**

The curve to add.

<a id="closePath"></a>

### .closePath() : CurvePath

Adds a line curve to close the path.

**Returns:** A reference to this curve path.

<a id="getCurveLengths"></a>

### .getCurveLengths() : Array.<number>

Returns list of cumulative curve lengths of the defined curves.

**Returns:** The curve lengths.

<a id="getPoint"></a>

### .getPoint( t : number, optionalTarget : Vector2 | Vector3 ) : Vector2 | Vector3

This method returns a vector in 2D or 3D space (depending on the curve definitions) for the given interpolation factor.

**t**

A interpolation factor representing a position on the curve. Must be in the range `[0,1]`.

**optionalTarget**

The optional target vector the result is written to.

**Overrides:** [Curve#getPoint](Curve.md#getPoint)

**Returns:** The position on the curve. It can be a 2D or 3D vector depending on the curve definition.

<a id="Source"></a>

## Source

[src/extras/core/CurvePath.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/core/CurvePath.js)
