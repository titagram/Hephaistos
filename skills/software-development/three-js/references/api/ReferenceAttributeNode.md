> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ReferenceAttributeNode.html.md) · [API online](https://threejs.org/docs/pages/ReferenceAttributeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ReferenceAttributeNode"></a>

# ReferenceAttributeNode

This node binds a buffer attribute that is a property of the rendered object, like the matrices of an instanced mesh. Unlike [BufferAttributeNode](BufferAttributeNode.md), the attribute isn't part of the program: each object binds its own attribute, so objects can share a program.

Matrices are bound as columns. Storage buffer attributes are bound as storage buffers.

## Code Example

```js
const matrix = referenceAttribute( 'instanceMatrix', 'mat4' );
const color = referenceAttribute( 'instanceColor' );
```

<a id="Constructor"></a>

## Constructor

### new ReferenceAttributeNode( property : string, nodeType : string, object : Object )

Constructs a new reference attribute node.

**property**

The name of the property the node refers to.

**nodeType**

The node type. Inferred from the attribute if not set.

Default is `null`.

**object**

The object the property belongs to. The rendered object if not set.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="object"></a>

### .object : Object

The object the property belongs to. If `null`, the rendered object is used.

Default is `null`.

### .properties : Array.<string>

The property name might have dots so nested properties can be referred. The hierarchy of the names is stored inside this array.

<a id="property"></a>

### .property : string

The name of the property the node refers to.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Returns the node type, inferred from the attribute if not set.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getAttribute"></a>

### .getAttribute( object : Object3D ) : BufferAttribute | InterleavedBufferAttribute

Returns the attribute the node binds when rendering the given object.

**object**

The rendered object.

**Returns:** The buffer attribute.

<a id="getValueFromReference"></a>

### .getValueFromReference( object : Object ) : BufferAttribute | InterleavedBufferAttribute

Returns the value of the referred property of the given object.

**object**

The object.

**Returns:** The value of the referred property.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node

Sets up the attribute nodes.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The attribute node.

<a id="Source"></a>

## Source

[src/nodes/accessors/ReferenceAttributeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/ReferenceAttributeNode.js)
