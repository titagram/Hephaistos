> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StorageBufferNode.html.md) · [API online](https://threejs.org/docs/pages/StorageBufferNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → BufferNode →*

<a id="StorageBufferNode"></a>

# StorageBufferNode

This node is used in context of compute shaders and allows to define a storage buffer for data. A typical workflow is to create instances of this node with the convenience functions `attributeArray()` or `instancedArray()`, setup up a compute shader that writes into the buffers and then convert the storage buffers to attribute nodes for rendering.

## Code Example

```js
const positionBuffer = instancedArray( particleCount, 'vec3' ); // the storage buffer node
const computeInit = Fn( () => { // the compute shader
	const position = positionBuffer.element( instanceIndex );
	// compute position data
	position.x = 1;
	position.y = 1;
	position.z = 1;
} )().compute( particleCount );
const particleMaterial = new THREE.SpriteNodeMaterial();
particleMaterial.positionNode = positionBuffer.toAttribute();
renderer.computeAsync( computeInit );
```

<a id="Constructor"></a>

## Constructor

### new StorageBufferNode( value : StorageBufferAttribute | StorageInstancedBufferAttribute | BufferAttribute, bufferType : string | Struct, bufferCount : number )

Constructs a new storage buffer node.

**value**

The buffer data.

**bufferType**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**bufferCount**

The buffer count.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="access"></a>

### .access : string

The access type of the texture node.

Default is `'readWrite'`.

<a id="global"></a>

### .global : boolean

`StorageBufferNode` sets this property to `true` by default.

Default is `true`.

**Overrides:** [BufferNode#global](https://threejs.org/docs/pages/BufferNode.html#global)

<a id="isAtomic"></a>

### .isAtomic : boolean

Whether the node is atomic or not.

Default is `false`.

<a id="isPBO"></a>

### .isPBO : boolean

Whether the node represents a PBO or not. Only relevant for WebGL.

Default is `false`.

<a id="isStorageBufferNode"></a>

### .isStorageBufferNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="structTypeNode"></a>

### .structTypeNode : StructTypeNode

The buffer struct type.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="element"></a>

### .element( indexNode : IndexNode ) : StorageArrayElementNode

Enables element access with the given index node.

**indexNode**

The index node.

**Returns:** A node representing the element access.

<a id="generate"></a>

### .generate( builder : NodeBuilder ) : string

Generates the code snippet of the storage buffer node.

**builder**

The current node builder.

**Overrides:** [BufferNode#generate](https://threejs.org/docs/pages/BufferNode.html#generate)

**Returns:** The generated code snippet.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the struct type if present.

**builder**

The current node builder.

**Overrides:** [BufferNode#generateNodeType](https://threejs.org/docs/pages/BufferNode.html#generateNodeType)

**Returns:** The node type.

<a id="getAttributeData"></a>

### .getAttributeData() : Object

Returns attribute data for this storage buffer node.

**Returns:** The attribute data.

<a id="getHash"></a>

### .getHash( builder : NodeBuilder ) : string

This method is overwritten since the buffer data might be shared and thus the hash should be shared as well.

**builder**

The current node builder.

**Overrides:** [BufferNode#getHash](https://threejs.org/docs/pages/BufferNode.html#getHash)

**Returns:** The hash.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return a fixed value `'indirectStorageBuffer'` or `'storageBuffer'`.

**builder**

The current node builder.

**Overrides:** [BufferNode#getInputType](BufferNode.md#getInputType)

**Returns:** The input type.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Returns the type of a member of the struct.

**builder**

The current node builder.

**name**

The name of the member.

**Overrides:** [BufferNode#getMemberType](https://threejs.org/docs/pages/BufferNode.html#getMemberType)

**Returns:** The type of the member.

<a id="getPBO"></a>

### .getPBO() : boolean

Returns the `isPBO` value.

**Returns:** Whether the node represents a PBO or not.

<a id="setAccess"></a>

### .setAccess( value : string ) : StorageBufferNode

Defines the node access.

**value**

The node access.

**Returns:** A reference to this node.

<a id="setAtomic"></a>

### .setAtomic( value : boolean ) : StorageBufferNode

Defines whether the node is atomic or not.

**value**

The atomic flag.

**Returns:** A reference to this node.

<a id="setPBO"></a>

### .setPBO( value : boolean ) : StorageBufferNode

Defines whether this node is a PBO or not. Only relevant for WebGL.

**value**

The value so set.

**Returns:** A reference to this node.

<a id="toAtomic"></a>

### .toAtomic() : StorageBufferNode

Convenience method for making this node atomic.

**Returns:** A reference to this node.

<a id="toReadOnly"></a>

### .toReadOnly() : StorageBufferNode

Convenience method for configuring a read-only node access.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/accessors/StorageBufferNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/StorageBufferNode.js)
