> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SplineCurve.html.md) · [API online](https://threejs.org/docs/pages/SplineCurve.html)

*Inheritance: Curve →*

<a id="SplineCurve"></a>

# SplineCurve

A curve representing a 2D spline curve.

## Code Example

```js
// Create a sine-like wave
const curve = new THREE.SplineCurve( [
	new THREE.Vector2( -10, 0 ),
	new THREE.Vector2( -5, 5 ),
	new THREE.Vector2( 0, 0 ),
	new THREE.Vector2( 5, -5 ),
	new THREE.Vector2( 10, 0 )
] );
const points = curve.getPoints( 50 );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xff0000 } );
// Create the final object to add to the scene
const splineObject = new THREE.Line( geometry, material );
```

<a id="Constructor"></a>

## Constructor

### new SplineCurve( points : Array.<Vector2> )

Constructs a new 2D spline curve.

**points**

An array of 2D points defining the curve.

<a id="Properties"></a>

## Properties

<a id="isSplineCurve"></a>

### .isSplineCurve : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="points"></a>

### .points : Array.<Vector2>

An array of 2D points defining the curve.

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

[src/extras/curves/SplineCurve.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/curves/SplineCurve.js)
