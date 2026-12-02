> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Frustum.html.md) · [API online](https://threejs.org/docs/pages/Frustum.html)

<a id="Frustum"></a>

# Frustum

Frustums are used to determine what is inside the camera's field of view. They help speed up the rendering process - objects which lie outside a camera's frustum can safely be excluded from rendering.

This class is mainly intended for use internally by a renderer.

<a id="Constructor"></a>

## Constructor

### new Frustum( p0 : Plane, p1 : Plane, p2 : Plane, p3 : Plane, p4 : Plane, p5 : Plane )

Constructs a new frustum.

**p0**

The first plane that encloses the frustum.

**p1**

The second plane that encloses the frustum.

**p2**

The third plane that encloses the frustum.

**p3**

The fourth plane that encloses the frustum.

**p4**

The fifth plane that encloses the frustum.

**p5**

The sixth plane that encloses the frustum.

<a id="Properties"></a>

## Properties

<a id="planes"></a>

### .planes : Array.<Plane>

This array holds the planes that enclose the frustum.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : Frustum

Returns a new frustum with copied values from this instance.

**Returns:** A clone of this instance.

<a id="containsPoint"></a>

### .containsPoint( point : Vector3 ) : boolean

Returns `true` if the given point lies within the frustum.

**point**

The point to test.

**Returns:** Whether the point lies within this frustum or not.

<a id="copy"></a>

### .copy( frustum : Frustum ) : Frustum

Copies the values of the given frustum to this instance.

**frustum**

The frustum to copy.

**Returns:** A reference to this frustum.

<a id="intersectsBox"></a>

### .intersectsBox( box : Box3 ) : boolean

Returns `true` if the given bounding box is intersecting this frustum.

This is a fast, conservative test that favors performance over precision. It can report false positives for large boxes that lie outside the frustum but are not separated by a single frustum plane. It never reports false negatives, so it is safe for culling.

**box**

The bounding box to test.

**Returns:** Whether the bounding box is intersecting this frustum or not.

<a id="intersectsObject"></a>

### .intersectsObject( object : Object3D ) : boolean

Returns `true` if the 3D object's bounding sphere is intersecting this frustum.

Note that the 3D object must have a geometry so that the bounding sphere can be calculated.

**object**

The 3D object to test.

**Returns:** Whether the 3D object's bounding sphere is intersecting this frustum or not.

<a id="intersectsSphere"></a>

### .intersectsSphere( sphere : Sphere ) : boolean

Returns `true` if the given bounding sphere is intersecting this frustum.

This is a fast, conservative test that favors performance over precision. It can report false positives for spheres that lie outside the frustum but are not separated by a single frustum plane. It never reports false negatives, so it is safe for culling.

**sphere**

The bounding sphere to test.

**Returns:** Whether the bounding sphere is intersecting this frustum or not.

<a id="intersectsSprite"></a>

### .intersectsSprite( sprite : Sprite ) : boolean

Returns `true` if the given sprite is intersecting this frustum.

**sprite**

The sprite to test.

**Returns:** Whether the sprite is intersecting this frustum or not.

<a id="set"></a>

### .set( p0 : Plane, p1 : Plane, p2 : Plane, p3 : Plane, p4 : Plane, p5 : Plane ) : Frustum

Sets the frustum planes by copying the given planes.

**p0**

The first plane that encloses the frustum.

**p1**

The second plane that encloses the frustum.

**p2**

The third plane that encloses the frustum.

**p3**

The fourth plane that encloses the frustum.

**p4**

The fifth plane that encloses the frustum.

**p5**

The sixth plane that encloses the frustum.

**Returns:** A reference to this frustum.

<a id="setFromProjectionMatrix"></a>

### .setFromProjectionMatrix( m : Matrix4, coordinateSystem : WebGLCoordinateSystem | WebGPUCoordinateSystem, reversedDepth : boolean ) : Frustum

Sets the frustum planes from the given projection matrix.

**m**

The projection matrix.

**coordinateSystem**

The coordinate system.

**reversedDepth**

Whether to use a reversed depth.

Default is `false`.

**Returns:** A reference to this frustum.

<a id="Source"></a>

## Source

[src/math/Frustum.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/Frustum.js)
