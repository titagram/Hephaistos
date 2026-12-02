> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/QuadraticBezierCurve.html.md) · [API online](https://threejs.org/docs/pages/QuadraticBezierCurve.html)

*Inheritance: Curve →*

<a id="QuadraticBezierCurve"></a>

# QuadraticBezierCurve

A curve representing a 2D Quadratic Bezier curve.

## Code Example

```js
const curve = new THREE.QuadraticBezierCurve(
	new THREE.Vector2( - 10, 0 ),
	new THREE.Vector2( 20, 15 ),
	new THREE.Vector2( 10, 0 )
)
const points = curve.getPoints( 50 );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xff0000 } );
// Create the final object to add to the scene
const curveObject = new THREE.Line( geometry, material );
```

<a id="Constructor"></a>

## Constructor

### new QuadraticBezierCurve( v0 : Vector2, v1 : Vector2, v2 : Vector2 )

Constructs a new Quadratic Bezier curve.

**v0**

The start point.

**v1**

The control point.

**v2**

The end point.

<a id="Properties"></a>

## Properties

<a id="isQuadraticBezierCurve"></a>

### .isQuadraticBezierCurve : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="v0"></a>

### .v0 : Vector2

The start point.

<a id="v1"></a>

### .v1 : Vector2

The control point.

<a id="v2"></a>

### .v2 : Vector2

The end point.

<a id="Methods"></a>

## Methods

<a id="getPoint"></a>

### .getPoint( t : number, optionalTarget : Vector2 ) : Vector2

Returns a point on the curve.

**t**

A interpolation factor representing a position on the curve. Must be in the range `[0,1]`.

**optionalTarget**

The optional target vector the result is written to.

**Overrides:** [Curve#getPoint](Curve.md#getPoint)

**Returns:** The position on the curve.

<a id="Source"></a>

## Source

[src/extras/curves/QuadraticBezierCurve.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/curves/QuadraticBezierCurve.js)
