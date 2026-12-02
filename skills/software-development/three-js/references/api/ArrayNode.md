> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ArrayNode.html.md) · [API online](https://threejs.org/docs/pages/ArrayNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ArrayNode"></a>

# ArrayNode

ArrayNode represents a collection of nodes, typically created using the [array](TSL.md#array) function.

## Code Example

```js
const colors = array( [
	vec3( 1, 0, 0 ),
	vec3( 0, 1, 0 ),
	vec3( 0, 0, 1 )
] );
const redColor = tintColors.element( 0 );
```

<a id="Constructor"></a>

## Constructor

### new ArrayNode( nodeType : string, count : number, values : Array.<Node> )

Constructs a new array node.

**nodeType**

The data type of the elements.

**count**

Size of the array.

**values**

Array default values.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="count"></a>

### .count : number

Array size.

<a id="isArrayNode"></a>

### .isArrayNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="values"></a>

### .values : Array.<Node>

Array default values.

<a id="Methods"></a>

## Methods

<a id="generate"></a>

### .generate( builder : NodeBuilder ) : string

This method builds the output node and returns the resulting array as a shader string.

**builder**

The current node builder.

**Overrides:** [Node#generate](Node.md#generate)

**Returns:** The generated shader string.

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Returns the node's type.

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The type of the node.

<a id="getArrayCount"></a>

### .getArrayCount( builder : NodeBuilder ) : number

Returns the number of elements in the node array.

**builder**

The current node builder.

**Overrides:** [Node#getArrayCount](Node.md#getArrayCount)

**Returns:** The number of elements in the node array.

<a id="getElementType"></a>

### .getElementType( builder : NodeBuilder ) : string

Returns the node's type.

**builder**

The current node builder.

**Overrides:** [Node#getElementType](Node.md#getElementType)

**Returns:** The type of the node.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Returns the type of a member variable.

**builder**

The current node builder.

**name**

The name of the member variable.

**Overrides:** [Node#getMemberType](Node.md#getMemberType)

**Returns:** The type of the member variable.

<a id="Source"></a>

## Source

[src/nodes/core/ArrayNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/ArrayNode.js)
