> Three.js r187 · Core / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FrustumArray.html.md) · [API online](https://threejs.org/docs/pages/FrustumArray.html)

<a id="FrustumArray"></a>

# FrustumArray

FrustumArray is used to determine if an object is visible in at least one camera from an array of cameras. This is particularly useful for multi-view renderers.

<a id="Constructor"></a>

## Constructor

### new FrustumArray()

Constructs a new frustum array.

<a id="Properties"></a>

## Properties

<a id="coordinateSystem"></a>

### .coordinateSystem : WebGLCoordinateSystem | WebGPUCoordinateSystem

The coordinate system to use.

Default is `WebGLCoordinateSystem`.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : FrustumArray

Returns a new frustum array with copied values from this instance.

**Returns:** A clone of this instance.

<a id="containsPoint"></a>

### .containsPoint( point : Vector3 ) : boolean

Returns `true` if the given point lies within any cached frustum.

[FrustumArray#setFromArrayCamera](#setFromArrayCamera) must be called once per render before this method.

**point**

The point to test.

**Returns:** Whether the point is visible in any camera.

<a id="copy"></a>

### .copy( source : FrustumArray ) : FrustumArray

Copies the values of the given frustum array to this instance.

**source**

The frustum array to copy.

**Returns:** A reference to this frustum array.

<a id="getFrustum"></a>

### .getFrustum( index : number ) : Frustum | undefined

Returns the cached frustum for the sub-camera at the given index.

**index**

The sub-camera index.

**Returns:** The cached frustum.

<a id="intersectsBox"></a>

### .intersectsBox( box : Box3 ) : boolean

Returns `true` if the given bounding box is intersecting any cached frustum.

[FrustumArray#setFromArrayCamera](#setFromArrayCamera) must be called once per render before this method.

**box**

The bounding box to test.

**Returns:** Whether the box is visible in any camera.

<a id="intersectsObject"></a>

### .intersectsObject( object : Object3D ) : boolean

Returns `true` if the 3D object's bounding sphere is intersecting any cached frustum.

[FrustumArray#setFromArrayCamera](#setFromArrayCamera) must be called once per render before this method.

**object**

The 3D object to test.

**Returns:** Whether the 3D object is visible in any camera.

<a id="intersectsSphere"></a>

### .intersectsSphere( sphere : Sphere ) : boolean

Returns `true` if the given bounding sphere is intersecting any cached frustum.

[FrustumArray#setFromArrayCamera](#setFromArrayCamera) must be called once per render before this method.

**sphere**

The bounding sphere to test.

**Returns:** Whether the sphere is visible in any camera.

<a id="intersectsSprite"></a>

### .intersectsSprite( sprite : Sprite ) : boolean

Returns `true` if the given sprite is intersecting any cached frustum.

[FrustumArray#setFromArrayCamera](#setFromArrayCamera) must be called once per render before this method.

**sprite**

The sprite to test.

**Returns:** Whether the sprite is visible in any camera.

<a id="setFromArrayCamera"></a>

### .setFromArrayCamera( cameraArray : ArrayCamera ) : FrustumArray

Computes and caches a frustum for each camera of the given array camera.

**cameraArray**

The array camera whose sub-cameras define the frustums.

**Returns:** A reference to this frustum array.

<a id="Source"></a>

## Source

[src/math/FrustumArray.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/math/FrustumArray.js)
