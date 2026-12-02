> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UniformNode.html.md) · [API online](https://threejs.org/docs/pages/UniformNode.html)

*Inheritance: EventDispatcher → Node → InputNode →*

<a id="UniformNode"></a>

# UniformNode

Class for representing a uniform.

<a id="Constructor"></a>

## Constructor

### new UniformNode( value : any, nodeType : string )

Constructs a new uniform node.

**value**

The value of this node. Usually a JS primitive or three.js object (vector, matrix, color, texture).

**nodeType**

The node type. If no explicit type is defined, the node tries to derive the type from its value.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="groupNode"></a>

### .groupNode : UniformGroupNode

The uniform group of this uniform. By default, uniforms are managed per object but they might belong to a shared group which is updated per frame or render call.

<a id="isUniformNode"></a>

### .isUniformNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name or label of the uniform.

Default is `''`.

**Overrides:** [InputNode#name](https://threejs.org/docs/pages/InputNode.html#name)

<a id="Methods"></a>

## Methods

<a id="getGroup"></a>

### .getGroup() : UniformGroupNode

Returns the [UniformNode#groupNode](#groupNode).

**Returns:** The uniform group.

<a id="getSharedNode"></a>

### .getSharedNode( builder : NodeBuilder ) : UniformNode

Uniform nodes with the same hash share a single uniform. This method returns the node the shared uniform refers to which is the first node registered for the hash.

**builder**

The current node builder.

**Returns:** The node the shared uniform refers to.

<a id="getUniformHash"></a>

### .getUniformHash( builder : NodeBuilder ) : string

By default, this method returns the result of [Node#getHash](Node.md#getHash) but derived classes might overwrite this method with a different implementation.

**builder**

The current node builder.

**Returns:** The uniform hash.

<a id="label"></a>

### .label( name : string ) : UniformNode

Sets the [UniformNode#name](#name) property.

**name**

The name of the uniform.

**Deprecated:** Yes

**Returns:** A reference to this node.

<a id="setGroup"></a>

### .setGroup( group : UniformGroupNode ) : UniformNode

Sets the [UniformNode#groupNode](#groupNode) property.

**group**

The uniform group.

**Returns:** A reference to this node.

<a id="setName"></a>

### .setName( name : string ) : UniformNode

Sets the [UniformNode#name](#name) property.

**name**

The name of the uniform.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/core/UniformNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/UniformNode.js)
