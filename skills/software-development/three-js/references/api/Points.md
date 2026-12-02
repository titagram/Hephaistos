> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Points.html.md) · [API online](https://threejs.org/docs/pages/Points.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Points"></a>

# Points

A class for displaying points or point clouds.

<a id="Constructor"></a>

## Constructor

### new Points( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new point cloud.

**geometry**

The points geometry.

**material**

The points material.

<a id="Properties"></a>

## Properties

<a id="geometry"></a>

### .geometry : BufferGeometry

The points geometry.

<a id="isPoints"></a>

### .isPoints : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="material"></a>

### .material : Material | Array.<Material>

The line material.

Default is `PointsMaterial`.

<a id="morphTargetDictionary"></a>

### .morphTargetDictionary : Object.<string, number> | undefined

A dictionary representing the morph targets in the geometry. The key is the morph targets name, the value its attribute index. This member is `undefined` by default and only set when morph targets are detected in the geometry.

Default is `undefined`.

<a id="morphTargetInfluences"></a>

### .morphTargetInfluences : Array.<number> | undefined

An array of weights typically in the range `[0,1]` that specify how much of the morph is applied. This member is `undefined` by default and only set when morph targets are detected in the geometry.

Default is `undefined`.

<a id="Methods"></a>

## Methods

<a id="intersectsFrustum"></a>

### .intersectsFrustum( frustum : Frustum | FrustumArray ) : boolean

Returns `true` if this point cloud intersects the given frustum.

**frustum**

The frustum to test.

**Overrides:** [Object3D#intersectsFrustum](Object3D.md#intersectsFrustum)

**Returns:** Whether this point cloud intersects the given frustum or not.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and this point cloud.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Object3D#raycast](Object3D.md#raycast)

<a id="updateMorphTargets"></a>

### .updateMorphTargets()

Sets the values of [Points#morphTargetDictionary](#morphTargetDictionary) and [Points#morphTargetInfluences](#morphTargetInfluences) to make sure existing morph targets can influence this 3D object.

<a id="Source"></a>

## Source

[src/objects/Points.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Points.js)
