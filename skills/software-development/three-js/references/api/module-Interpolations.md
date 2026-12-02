> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-Interpolations.html.md) · [API online](https://threejs.org/docs/pages/module-Interpolations.html)

<a id="Interpolations"></a>

# Interpolations

Interpolations contains spline and Bézier functions internally used by concrete curve classes.

Bezier Curves formulas obtained from: https://en.wikipedia.org/wiki/B%C3%A9zier\_curve

<a id="Methods"></a>

## Methods

<a id="CatmullRom"></a>

### .CatmullRom( t : number, p0 : number, p1 : number, p2 : number, p3 : number ) : number (inner)

Computes a point on a Catmull-Rom spline.

**t**

The interpolation factor.

**p0**

The first control point.

**p1**

The second control point.

**p2**

The third control point.

**p3**

The fourth control point.

**Returns:** The calculated point on a Catmull-Rom spline.

<a id="CubicBezier"></a>

### .CubicBezier( t : number, p0 : number, p1 : number, p2 : number, p3 : number ) : number (inner)

Computes a point on a Cubic Bezier curve.

**t**

The interpolation factor.

**p0**

The first control point.

**p1**

The second control point.

**p2**

The third control point.

**p3**

The fourth control point.

**Returns:** The calculated point on a Cubic Bezier curve.

<a id="QuadraticBezier"></a>

### .QuadraticBezier( t : number, p0 : number, p1 : number, p2 : number ) : number (inner)

Computes a point on a Quadratic Bezier curve.

**t**

The interpolation factor.

**p0**

The first control point.

**p1**

The second control point.

**p2**

The third control point.

**Returns:** The calculated point on a Quadratic Bezier curve.

<a id="Source"></a>

## Source

[src/extras/core/Interpolations.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/core/Interpolations.js)
