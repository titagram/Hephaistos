> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UniformArrayNode.html.md) · [API online](https://threejs.org/docs/pages/UniformArrayNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode → BufferNode →*

<a id="UniformArrayNode"></a>

# UniformArrayNode

Similar to [BufferNode](BufferNode.md) this module represents array-like data as uniform buffers. Unlike [BufferNode](BufferNode.md), it can handle more common data types in the array (e.g `three.js` primitives) and automatically manage buffer padding. It should be the first choice when working with uniforms buffers.

## Code Example

```js
const tintColors = uniformArray( [
	new Color( 1, 0, 0 ),
	new Color( 0, 1, 0 ),
	new Color( 0, 0, 1 )
], 'color' );
const redColor = tintColors.element( 0 );
```

<a id="Constructor"></a>

## Constructor

### new UniformArrayNode( value : Array.<any>, elementType : string )

Constructs a new uniform array node.

**value**

Array holding the buffer data.

**elementType**

The data type of a buffer element.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="array"></a>

### .array : Array.<any>

Array holding the buffer data. Unlike [BufferNode](BufferNode.md), the array can hold number primitives as well as three.js objects like vectors, matrices or colors.

<a id="elementType"></a>

### .elementType : string

The data type of an array element.

<a id="isArrayBufferNode"></a>

### .isArrayBufferNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="updateType"></a>

### .updateType : string

Overwritten since uniform array nodes are updated per render.

Default is `'render'`.

**Overrides:** [BufferNode#updateType](https://threejs.org/docs/pages/BufferNode.html#updateType)

<a id="Methods"></a>

## Methods

<a id="element"></a>

### .element( indexNode : IndexNode ) : UniformArrayElementNode

Overwrites the default `element()` method to provide element access based on [UniformArrayNode](UniformArrayNode.md).

**indexNode**

The index node.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is inferred from the padded type.

**builder**

The current node builder.

**Overrides:** [BufferNode#generateNodeType](https://threejs.org/docs/pages/BufferNode.html#generateNodeType)

**Returns:** The node type.

<a id="getElementType"></a>

### .getElementType( builder : NodeBuilder ) : string

The data type of the array elements.

**builder**

The current node builder.

**Overrides:** [BufferNode#getElementType](BufferNode.md#getElementType)

**Returns:** The element type.

<a id="getPaddedType"></a>

### .getPaddedType( builder : NodeBuilder ) : string

Returns the padded type based on the element type.

**builder**

The current node builder.

**Returns:** The padded type.

<a id="onUpdate"></a>

### .onUpdate( callback : function, updateType : string ) : UniformArrayNode

Composes a user-defined update with the buffer transfer.

**callback**

The update function.

**updateType**

The update type.

**Overrides:** [BufferNode#onUpdate](https://threejs.org/docs/pages/BufferNode.html#onUpdate)

**Returns:** A reference to this node.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : null

Implement the value buffer creation based on the array data.

**builder**

A reference to the current node builder.

**Overrides:** [BufferNode#setup](https://threejs.org/docs/pages/BufferNode.html#setup)

<a id="updateBuffer"></a>

### .updateBuffer()

The method makes sure to correctly transfer the data from the (complex) objects in the array to the internal, correctly padded value buffer.

<a id="Source"></a>

## Source

[src/nodes/accessors/UniformArrayNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/UniformArrayNode.js)
