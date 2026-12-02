> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SkinnedMesh.html.md) · [API online](https://threejs.org/docs/pages/SkinnedMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="SkinnedMesh"></a>

# SkinnedMesh

A mesh that has a [Skeleton](Skeleton.md) that can then be used to animate the vertices of the geometry with skinning/skeleton animation.

Next to a valid skeleton, the skinned mesh requires skin indices and weights as buffer attributes in its geometry. These attribute define which bones affect a single vertex to a certain extend.

Typically skinned meshes are not created manually but loaders like [GLTFLoader](GLTFLoader.md) or [FBXLoader](FBXLoader.md) import respective models.

<a id="Constructor"></a>

## Constructor

### new SkinnedMesh( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new skinned mesh.

**geometry**

The mesh geometry.

**material**

The mesh material.

<a id="Properties"></a>

## Properties

<a id="bindMatrix"></a>

### .bindMatrix : Matrix4

The base matrix that is used for the bound bone transforms.

<a id="bindMatrixInverse"></a>

### .bindMatrixInverse : Matrix4

The base matrix that is used for resetting the bound bone transforms.

<a id="bindMode"></a>

### .bindMode : AttachedBindMode | DetachedBindMode

`AttachedBindMode` means the skinned mesh shares the same world space as the skeleton. This is not true when using `DetachedBindMode` which is useful when sharing a skeleton across multiple skinned meshes.

Default is `AttachedBindMode`.

<a id="boundingBox"></a>

### .boundingBox : Box3

The bounding box of the skinned mesh. Can be computed via [SkinnedMesh#computeBoundingBox](#computeBoundingBox).

Default is `null`.

<a id="boundingSphere"></a>

### .boundingSphere : Sphere

The bounding sphere of the skinned mesh. Can be computed via [SkinnedMesh#computeBoundingSphere](#computeBoundingSphere).

Default is `null`.

<a id="isSkinnedMesh"></a>

### .isSkinnedMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="applyBoneTransform"></a>

### .applyBoneTransform( index : number, target : Vector3 | Vector4 ) : Vector3 | Vector4

Applies the bone transform associated with the given index to the given vector. Can be used to transform positions or direction vectors by providing a Vector4 with 1 or 0 in the w component respectively. Returns the updated vector.

**index**

The vertex index.

**target**

The target object that is used to store the method's result.

**Returns:** The updated vertex attribute data.

<a id="bind"></a>

### .bind( skeleton : Skeleton, bindMatrix : Matrix4 )

Binds the given skeleton to the skinned mesh.

**skeleton**

The skeleton to bind.

**bindMatrix**

The bind matrix. If no bind matrix is provided, the skinned mesh's world matrix will be used instead.

<a id="computeBoundingBox"></a>

### .computeBoundingBox()

Computes the bounding box of the skinned mesh, and updates [SkinnedMesh#boundingBox](#boundingBox). The bounding box is not automatically computed by the engine; this method must be called by your app. If the skinned mesh is animated, the bounding box should be recomputed per frame in order to reflect the current animation state.

<a id="computeBoundingSphere"></a>

### .computeBoundingSphere()

Computes the bounding sphere of the skinned mesh, and updates [SkinnedMesh#boundingSphere](#boundingSphere). The bounding sphere is automatically computed by the engine once when it is needed, e.g., for ray casting and view frustum culling. If the skinned mesh is animated, the bounding sphere should be recomputed per frame in order to reflect the current animation state.

<a id="normalizeSkinWeights"></a>

### .normalizeSkinWeights()

Normalizes the skin weights which are defined as a buffer attribute in the skinned mesh's geometry.

### .pose()

This method sets the skinned mesh in the rest pose).

<a id="Source"></a>

## Source

[src/objects/SkinnedMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/SkinnedMesh.js)
