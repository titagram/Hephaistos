> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BufferNode.html.md) · [API online](https://threejs.org/docs/pages/BufferNode.html)

*Inheritance: EventDispatcher → Node → InputNode → UniformNode →*

<a id="BufferNode"></a>

# BufferNode

A special type of uniform node which represents array-like data as uniform buffers. The access usually happens via `element()` which returns an instance of [ArrayElementNode](ArrayElementNode.md). For example:

In general, it is recommended to use the more managed [UniformArrayNode](UniformArrayNode.md) since it handles more input types and automatically cares about buffer paddings.

## Code Example

```js
const bufferNode = buffer( array, 'mat4', count );
const matrixNode = bufferNode.element( index ); // access a matrix from the buffer
```

<a id="Constructor"></a>

## Constructor

### new BufferNode( value : Array.<number>, bufferType : string, bufferCount : number )

Constructs a new buffer node.

**value**

Array-like buffer data.

**bufferType**

The data type of the buffer.

**bufferCount**

The count of buffer elements.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="bufferCount"></a>

### .bufferCount : number

The uniform node that holds the value of the reference node.

Default is `0`.

<a id="bufferType"></a>

### .bufferType : string

The data type of the buffer.

<a id="isBufferNode"></a>

### .isBufferNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="updateRanges"></a>

### .updateRanges : Array.<{start: number, count: number}>

An array of update ranges.

<a id="Methods"></a>

## Methods

<a id="addUpdateRange"></a>

### .addUpdateRange( start : number, count : number )

Adds a range of data in the data array to be updated on the GPU.

**start**

Position at which to start update.

**count**

The number of components to update.

<a id="clearUpdateRanges"></a>

### .clearUpdateRanges()

Clears the update ranges.

<a id="getElementType"></a>

### .getElementType( builder : NodeBuilder ) : string

The data type of the buffer elements.

**builder**

The current node builder.

**Overrides:** [UniformNode#getElementType](https://threejs.org/docs/pages/UniformNode.html#getElementType)

**Returns:** The element type.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation to return a fixed value `'buffer'`.

**builder**

The current node builder.

**Overrides:** [UniformNode#getInputType](https://threejs.org/docs/pages/UniformNode.html#getInputType)

**Returns:** The input type.

<a id="Source"></a>

## Source

[src/nodes/accessors/BufferNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/BufferNode.js)
