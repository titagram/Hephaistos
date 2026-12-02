> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BufferAttributeNode.html.md) · [API online](https://threejs.org/docs/pages/BufferAttributeNode.html)

*Inheritance: EventDispatcher → Node → InputNode →*

<a id="BufferAttributeNode"></a>

# BufferAttributeNode

In earlier `three.js` versions it was only possible to define attribute data on geometry level. With `BufferAttributeNode`, it is also possible to do this on the node level.

```js
const geometry = new THREE.PlaneGeometry();
const positionAttribute = geometry.getAttribute( 'position' );
const colors = [];
for ( let i = 0; i < position.count; i ++ ) {
	colors.push( 1, 0, 0 );
}
material.colorNode = bufferAttribute( new THREE.Float32BufferAttribute( colors, 3 ) );
```

This new approach is especially interesting when geometry data are generated via compute shaders. The below line converts a storage buffer into an attribute node.

```js
material.positionNode = positionBuffer.toAttribute();
```

<a id="Constructor"></a>

## Constructor

### new BufferAttributeNode( value : BufferAttribute | InterleavedBufferAttribute | InterleavedBuffer | TypedArray, bufferType : string, bufferStride : number, bufferOffset : number )

Constructs a new buffer attribute node.

**value**

The attribute data.

**bufferType**

The buffer type (e.g. `'vec3'`).

Default is `null`.

**bufferStride**

The buffer stride.

Default is `0`.

**bufferOffset**

The buffer offset.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="attribute"></a>

### .attribute : BufferAttribute

A reference to the buffer attribute.

Default is `null`.

<a id="bufferOffset"></a>

### .bufferOffset : number

The buffer offset.

Default is `0`.

<a id="bufferStride"></a>

### .bufferStride : number

The buffer stride.

Default is `0`.

<a id="bufferType"></a>

### .bufferType : string

The buffer type (e.g. `'vec3'`).

Default is `null`.

<a id="global"></a>

### .global : boolean

`BufferAttributeNode` sets this property to `true` by default.

Default is `true`.

**Overrides:** [InputNode#global](https://threejs.org/docs/pages/InputNode.html#global)

<a id="instanced"></a>

### .instanced : boolean

Whether the attribute is instanced or not.

Default is `false`.

<a id="isBufferNode"></a>

### .isBufferNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="usage"></a>

### .usage : number

The usage property. Set this to `THREE.DynamicDrawUsage` via `.setUsage()`, if you are planning to update the attribute data per frame.

Default is `StaticDrawUsage`.

<a id="Methods"></a>

## Methods

<a id="generate"></a>

### .generate( builder : NodeBuilder ) : string

Generates the code snippet of the buffer attribute node.

**builder**

The current node builder.

**Overrides:** [InputNode#generate](https://threejs.org/docs/pages/InputNode.html#generate)

**Returns:** The generated code snippet.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the buffer attribute.

**builder**

The current node builder.

**Overrides:** [InputNode#generateNodeType](https://threejs.org/docs/pages/InputNode.html#generateNodeType)

**Returns:** The node type.

<a id="getHash"></a>

### .getHash( builder : NodeBuilder ) : string

This method is overwritten since the attribute data might be shared and thus the hash should be shared as well.

**builder**

The current node builder.

**Overrides:** [InputNode#getHash](https://threejs.org/docs/pages/InputNode.html#getHash)

**Returns:** The hash.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return a fixed value `'bufferAttribute'`.

**builder**

The current node builder.

**Overrides:** [InputNode#getInputType](InputNode.md#getInputType)

**Returns:** The input type.

<a id="getObjectAttribute"></a>

### .getObjectAttribute( object : Object3D ) : BufferAttribute | InterleavedBufferAttribute

Returns the buffer attribute to bind when rendering the given object. Nodes that bind attributes of the rendered object, like [ReferenceAttributeNode](ReferenceAttributeNode.md), overwrite it.

**object**

The rendered object.

**Returns:** The buffer attribute.

<a id="setInstanced"></a>

### .setInstanced( value : boolean ) : BufferAttributeNode

Sets the `instanced` property to the given value.

**value**

The value to set.

**Returns:** A reference to this node.

<a id="setUsage"></a>

### .setUsage( value : number ) : BufferAttributeNode

Sets the `usage` property to the given value.

**value**

The usage to set.

**Returns:** A reference to this node.

<a id="setup"></a>

### .setup( builder : NodeBuilder )

Depending on which value was passed to the node, `setup()` behaves differently. If no instance of `BufferAttribute` was passed, the method creates an internal attribute and configures it respectively.

**builder**

The current node builder.

**Overrides:** [InputNode#setup](https://threejs.org/docs/pages/InputNode.html#setup)

<a id="Source"></a>

## Source

[src/nodes/accessors/BufferAttributeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/BufferAttributeNode.js)
