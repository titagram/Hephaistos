> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Ray.html.md) · [API online](https://threejs.org/docs/pages/Ray.html)

<a id="Ray"></a>

# Ray

A ray that emits from an origin in a certain direction. The class is used by [Raycaster](Raycaster.md) to assist with raycasting. Raycasting is used for mouse picking (working out what objects in the 3D space the mouse is over) amongst other things.

<a id="Constructor"></a>

## Constructor

### new Ray( origin : Vector3, direction : Vector3 )

Constructs a new ray.

**origin**

The origin of the ray.

Default is `(0,0,0)`.

**direction**

The (normalized) direction of the ray.

Default is `(0,0,-1)`.

<a id="Properties"></a>

## Properties

<a id="direction"></a>

### .direction : Vector3

The (normalized) direction of the ray.

<a id="origin"></a>

### .origin : Vector3

The origin of the ray.

<a id="Methods"></a>

## Methods

<a id="applyMatrix4"></a>

### .applyMatrix4( matrix4 : Matrix4 ) : Ray

Transforms this ray with the given 4x4 transformation matrix.

**matrix4**

The transformation matrix.

**Returns:** A reference to this ray.

<a id="at"></a>

### .at( t : number, target : Vector3 ) : Vector3

Returns a vector that is located at a given distance along this ray.

**t**

The distance along the ray to retrieve a position for.

**target**

The target vector that is used to store the method's result.

**Returns:** A position on the ray.

<a id="clone"></a>

### .clone() : Ray

Returns a new ray with copied values from this instance.

**Returns:** A clone of this instance.

<a id="closestPointToPoint"></a>

### .closestPointToPoint( point : Vector3, target : Vector3 ) : Vector3

Returns the point along this ray that is closest to the given point.

**point**

A point in 3D space to get the closet location on the ray for.

**target**

The target vector that is used to store the method's result.

**Returns:** The closest point on this ray.

<a id="copy"></a>

### .copy( ray : Ray ) : Ray

Copies the values of the given ray to this instance.

**ray**

The ray to copy.

**Returns:** A reference to this ray.

<a id="distanceSqToPoint"></a>

### .distanceSqToPoint( point : Vector3 ) : number

Returns the squared distance of the closest approach between this ray and the given point.

**point**

A point in 3D space to compute the distance to.

**Returns:** The squared distance.

<a id="distanceSqToSegment"></a>

### .distanceSqToSegment( v0 : Vector3, v1 : Vector3, optionalPointOnRay : Vector3, optionalPointOnSegment : Vector3 ) : number

Returns the squared distance between this ray and the given line segment.

**v0**

The start point of the line segment.

**v1**

The end point of the line segment.

**optionalPointOnRay**

When provided, it receives the point on this ray that is closest to the segment.

**optionalPointOnSegment**

When provided, it receives the point on the line segment that is closest to this ray.

**Returns:** The squared distance.

<a id="distanceToPlane"></a>

### .distanceToPlane( plane : Plane ) : number

Computes the distance from the ray's origin to the given plane. Returns `null` if the ray does not intersect with the plane.

**plane**

The plane to compute the distance to.

**Returns:** Whether this ray intersects with the given sphere or not.

<a id="distanceToPoint"></a>

### .distanceToPoint( point : Vector3 ) : number

Returns the distance of the closest approach between this ray and the given point.

**point**

A point in 3D space to compute the distance to.

**Returns:** The distance.

<a id="equals"></a>

### .equals( ray : Ray ) : boolean

Returns `true` if this ray is equal with the given one.

**ray**

The ray to test for equality.

**Returns:** Whether this ray is equal with the given one.

<a id="intersectBox"></a>

### .intersectBox( box : Box3, target : Vector3 ) : Vector3

Intersects this ray with the given bounding box, returning the intersection point or `null` if there is no intersection.

**box**

The box to intersect.

**target**

The target vector that is used to store the method's result.

**Returns:** The intersection point.

<a id="intersectPlane"></a>

### .intersectPlane( plane : Plane, target : Vector3 ) : Vector3

Intersects this ray with the given plane, returning the intersection point or `null` if there is no intersection.

**plane**

The plane to intersect.

**target**

The target vector that is used to store the method's result.

**Returns:** The intersection point.

<a id="intersectSphere"></a>

### .intersectSphere( sphere : Sphere, target : Vector3 ) : Vector3

Intersects this ray with the given sphere, returning the intersection point or `null` if there is no intersection.

**sphere**

The sphere to intersect.

**target**

The target vector that is used to store the method's result.

**Returns:** The intersection point.

<a id="intersectTriangle"></a>

### .intersectTriangle( a : Vector3, b : Vector3, c : Vector3, backfaceCulling : boolean, target : Vector3 ) : Vector3

Intersects this ray with the given triangle, returning the intersection point or `null` if there is no intersection.

**a**

The first vertex of the triangle.

**b**

The second vertex of the triangle.

**c**

The third vertex of the triangle.

**backfaceCulling**

Whether to use backface culling or not.

**target**

The target vector that is used to store the method's result.

**Returns:** The intersection point.

<a id="intersectsBox"></a>

### .intersectsBox( box : Box3 ) : boolean

Returns `true` if this ray intersects with the given box.

**box**

The box to intersect.

**Returns:** Whether this ray intersects with the given box or not.

<a id="intersectsPlane"></a>

### .intersectsPlane( plane : Plane ) : boolean

Returns `true` if this ray intersects with the given plane.

**plane**

The plane to intersect.

**Returns:** Whether this ray intersects with the given plane or not.

<a id="intersectsSphere"></a>

### .intersectsSphere( sphere : Sphere ) : boolean

Returns `true` if this ray intersects with the given sphere.

**sphere**

The sphere to intersect.

**Returns:** Whether this ray intersects with the given sphere or not.

<a id="lookAt"></a>

### .lookAt( v : Vector3 ) : Ray

Adjusts the direction of the ray to point at the given vector in world space.

**v**

The target position.

**Returns:** A reference to this ray.

<a id="recast"></a>

### .recast( t : number ) : Ray

Shift the origin of this ray along its direction by the given distance.

**t**

The distance along the ray to interpolate.

**Returns:** A reference to this ray.

<a id="set"></a>

### .set( origin : Vector3, direction : Vector3 ) : Ray

Sets the ray's components by copying the given values.

**origin**

The origin.

**direction**

The direction.

**Returns:** A reference to this ray.

<a id="Source"></a>

## Source

[src/math/Ray.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Ray.js)
