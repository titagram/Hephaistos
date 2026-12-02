> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineCurve3.html.md) · [API online](https://threejs.org/docs/pages/LineCurve3.html)

*Inheritance: Curve →*

<a id="LineCurve3"></a>

# LineCurve3

A curve representing a 3D line segment.

<a id="Constructor"></a>

## Constructor

### new LineCurve3( v1 : Vector3, v2 : Vector3 )

Constructs a new line curve.

**v1**

The start point.

**v2**

The end point.

<a id="Properties"></a>

## Properties

<a id="isLineCurve3"></a>

### .isLineCurve3 : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="v1"></a>

### .v1 : Vector3

The start point.

<a id="v2"></a>

### .v2 : Vector2

The end point.

<a id="Methods"></a>

## Methods

<a id="getPoint"></a>

### .getPoint( t : number, optionalTarget : Vector3 ) : Vector3

Returns a point on the line.

**t**

A interpolation factor representing a position on the line. Must be in the range `[0,1]`.

**optionalTarget**

The optional target vector the result is written to.

**Overrides:** [Curve#getPoint](Curve.md#getPoint)

**Returns:** The position on the line.

<a id="Source"></a>

## Source

[src/extras/curves/LineCurve3.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/curves/LineCurve3.js)
