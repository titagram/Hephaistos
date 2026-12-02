> Three.js r187 · Addons / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ConvexHull.html.md) · [API online](https://threejs.org/docs/pages/ConvexHull.html)

<a id="ConvexHull"></a>

# ConvexHull

Can be used to compute the convex hull in 3D space for a given set of points. It is primarily intended for [ConvexGeometry](ConvexGeometry.md).

This Quickhull 3D implementation is a port of [quickhull3d](https://github.com/maurizzzio/quickhull3d/) by Mauricio Poppe.

<a id="Import"></a>

## Import

ConvexHull is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ConvexHull } from 'three/addons/math/ConvexHull.js';
```

<a id="Constructor"></a>

## Constructor

### new ConvexHull()

Constructs a new convex hull.

<a id="Methods"></a>

## Methods

<a id="containsPoint"></a>

### .containsPoint( point : Vector3 ) : boolean

Returns `true` if the given point lies in the convex hull.

**point**

The point to test.

**Returns:** Whether the given point lies in the convex hull or not.

<a id="intersectRay"></a>

### .intersectRay( ray : Ray, target : Vector3 ) : Vector3

Computes the intersections point of the given ray and this convex hull.

**ray**

The ray to test.

**target**

The target vector that is used to store the method's result.

**Returns:** The intersection point. Returns `null` if not intersection was detected.

<a id="intersectsRay"></a>

### .intersectsRay( ray : Ray ) : boolean

Returns `true` if the given ray intersects with this convex hull.

**ray**

The ray to test.

**Returns:** Whether the given ray intersects with this convex hull or not.

<a id="makeEmpty"></a>

### .makeEmpty() : ConvexHull

Makes the convex hull empty.

**Returns:** A reference to this convex hull.

<a id="setFromObject"></a>

### .setFromObject( object : Object3D ) : ConvexHull

Computes the convex hull of the given 3D object (including its descendants), accounting for the world transforms of both the 3D object and its descendants.

**object**

The 3D object to compute the convex hull for.

**Returns:** A reference to this convex hull.

<a id="setFromPoints"></a>

### .setFromPoints( points : Array.<Vector3> ) : ConvexHull

Computes to convex hull for the given array of points.

**points**

The array of points in 3D space.

**Returns:** A reference to this convex hull.

<a id="Source"></a>

## Source

[examples/jsm/math/ConvexHull.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/math/ConvexHull.js)
