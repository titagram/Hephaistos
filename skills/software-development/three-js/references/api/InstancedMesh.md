> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InstancedMesh.html.md) · [API online](https://threejs.org/docs/pages/InstancedMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="InstancedMesh"></a>

# InstancedMesh

A special version of a mesh with instanced rendering support. Use this class if you have to render a large number of objects with the same geometry and material(s) but with different world transformations. The usage of 'InstancedMesh' will help you to reduce the number of draw calls and thus improve the overall rendering performance in your application.

<a id="Constructor"></a>

## Constructor

### new InstancedMesh( geometry : BufferGeometry, material : Material | Array.<Material>, count : number )

Constructs a new instanced mesh.

**geometry**

The mesh geometry.

**material**

The mesh material.

**count**

The number of instances.

<a id="Properties"></a>

## Properties

<a id="boundingBox"></a>

### .boundingBox : Box3

The bounding box of the instanced mesh. Can be computed via [InstancedMesh#computeBoundingBox](#computeBoundingBox).

Default is `null`.

<a id="boundingSphere"></a>

### .boundingSphere : Sphere

The bounding sphere of the instanced mesh. Can be computed via [InstancedMesh#computeBoundingSphere](#computeBoundingSphere).

Default is `null`.

<a id="count"></a>

### .count : number

The number of instances.

**Overrides:** [Mesh#count](Mesh.md#count)

<a id="instanceColor"></a>

### .instanceColor : InstancedBufferAttribute

Represents the color of all instances. You have to set its [BufferAttribute#needsUpdate](BufferAttribute.md#needsUpdate) flag to true if you modify instanced data via [InstancedMesh#setColorAt](#setColorAt).

Default is `null`.

<a id="instanceMatrix"></a>

### .instanceMatrix : InstancedBufferAttribute

Represents the local transformation of all instances. You have to set its [BufferAttribute#needsUpdate](BufferAttribute.md#needsUpdate) flag to true if you modify instanced data via [InstancedMesh#setMatrixAt](#setMatrixAt).

<a id="isInstancedMesh"></a>

### .isInstancedMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="morphTexture"></a>

### .morphTexture : DataTexture

Represents the morph target weights of all instances. You have to set its [Texture#needsUpdate](Texture.md#needsUpdate) flag to true if you modify instanced data via [InstancedMesh#setMorphAt](#setMorphAt).

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="computeBoundingBox"></a>

### .computeBoundingBox()

Computes the bounding box of the instanced mesh, and updates [InstancedMesh#boundingBox](#boundingBox). The bounding box is not automatically computed by the engine; this method must be called by your app. You may need to recompute the bounding box if an instance is transformed via [InstancedMesh#setMatrixAt](#setMatrixAt).

<a id="computeBoundingSphere"></a>

### .computeBoundingSphere()

Computes the bounding sphere of the instanced mesh, and updates [InstancedMesh#boundingSphere](#boundingSphere) The engine automatically computes the bounding sphere when it is needed, e.g., for ray casting or view frustum culling. You may need to recompute the bounding sphere if an instance is transformed via [InstancedMesh#setMatrixAt](#setMatrixAt).

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="getColorAt"></a>

### .getColorAt( index : number, color : Color ) : Color

Gets the color of the defined instance.

**index**

The instance index.

**color**

The target object that is used to store the method's result.

**Returns:** A reference to the target color.

<a id="getMatrixAt"></a>

### .getMatrixAt( index : number, matrix : Matrix4 ) : Matrix4

Gets the local transformation matrix of the defined instance.

**index**

The instance index.

**matrix**

The target object that is used to store the method's result.

**Returns:** A reference to the target matrix.

<a id="getMorphAt"></a>

### .getMorphAt( index : number, object : Mesh )

Gets the morph target weights of the defined instance.

**index**

The instance index.

**object**

The target object that is used to store the method's result.

<a id="setColorAt"></a>

### .setColorAt( index : number, color : Color ) : InstancedMesh

Sets the given color to the defined instance. Make sure you set the `needsUpdate` flag of [InstancedMesh#instanceColor](#instanceColor) to `true` after updating all the colors.

**index**

The instance index.

**color**

The instance color.

**Returns:** A reference to this instanced mesh.

<a id="setMatrixAt"></a>

### .setMatrixAt( index : number, matrix : Matrix4 ) : InstancedMesh

Sets the given local transformation matrix to the defined instance. Make sure you set the `needsUpdate` flag of [InstancedMesh#instanceMatrix](#instanceMatrix) to `true` after updating all the matrices.

**index**

The instance index.

**matrix**

The local transformation.

**Returns:** A reference to this instanced mesh.

<a id="setMorphAt"></a>

### .setMorphAt( index : number, object : Mesh ) : InstancedMesh

Sets the morph target weights to the defined instance. Make sure you set the `needsUpdate` flag of [InstancedMesh#morphTexture](#morphTexture) to `true` after updating all the influences.

**index**

The instance index.

**object**

A mesh which `morphTargetInfluences` property containing the morph target weights of a single instance.

**Returns:** A reference to this instanced mesh.

<a id="Source"></a>

## Source

[src/objects/InstancedMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/InstancedMesh.js)
