> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Mesh.html.md) · [API online](https://threejs.org/docs/pages/Mesh.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Mesh"></a>

# Mesh

Class representing triangular polygon mesh based objects.

## Code Example

```js
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
```

<a id="Constructor"></a>

## Constructor

### new Mesh( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new mesh.

**geometry**

The mesh geometry.

**material**

The mesh material.

<a id="Properties"></a>

## Properties

<a id="count"></a>

### .count : number

The number of instances of this mesh. Can only be used with [WebGPURenderer](WebGPURenderer.md).

Default is `1`.

<a id="geometry"></a>

### .geometry : BufferGeometry

The mesh geometry.

<a id="isMesh"></a>

### .isMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="material"></a>

### .material : Material | Array.<Material>

The mesh material.

Default is `MeshBasicMaterial`.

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

<a id="getVertexPosition"></a>

### .getVertexPosition( index : number, target : Vector3 ) : Vector3

Returns the local-space position of the vertex at the given index, taking into account the current animation state of both morph targets and skinning.

**index**

The vertex index.

**target**

The target object that is used to store the method's result.

**Returns:** The vertex position in local space.

<a id="intersectsFrustum"></a>

### .intersectsFrustum( frustum : Frustum | FrustumArray ) : boolean

Returns `true` if this mesh intersects the given frustum.

**frustum**

The frustum to test.

**Overrides:** [Object3D#intersectsFrustum](Object3D.md#intersectsFrustum)

**Returns:** Whether this mesh intersects the given frustum or not.

<a id="raycast"></a>

### .raycast( raycaster : Raycaster, intersects : Array.<Object> )

Computes intersection points between a casted ray and this line.

**raycaster**

The raycaster.

**intersects**

The target array that holds the intersection points.

**Overrides:** [Object3D#raycast](Object3D.md#raycast)

<a id="updateMorphTargets"></a>

### .updateMorphTargets()

Sets the values of [Mesh#morphTargetDictionary](#morphTargetDictionary) and [Mesh#morphTargetInfluences](#morphTargetInfluences) to make sure existing morph targets can influence this 3D object.

<a id="Source"></a>

## Source

[src/objects/Mesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/Mesh.js)
