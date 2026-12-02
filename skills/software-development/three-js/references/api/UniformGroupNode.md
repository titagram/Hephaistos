> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UniformGroupNode.html.md) · [API online](https://threejs.org/docs/pages/UniformGroupNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="UniformGroupNode"></a>

# UniformGroupNode

This node can be used to group single instances of [UniformNode](UniformNode.md) and manage them as a uniform buffer.

In most cases, the predefined nodes `objectGroup`, `renderGroup` and `frameGroup` will be used when defining the [UniformNode#groupNode](UniformNode.md#groupNode) property.

*   `objectGroup`: Uniform buffer per object.
*   `renderGroup`: Shared uniform buffer, updated once per render call.
*   `frameGroup`: Shared uniform buffer, updated once per frame.

<a id="Constructor"></a>

## Constructor

### new UniformGroupNode( name : string, shared : boolean, order : number, updateType : string | null )

Constructs a new uniform group node.

**name**

The name of the uniform group node.

**shared**

Whether this uniform group node is shared or not.

Default is `false`.

**order**

Influences the internal sorting.

Default is `1`.

**updateType**

The update type of the uniform group node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isUniformGroup"></a>

### .isUniformGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the uniform group node.

**Overrides:** [Node#name](Node.md#name)

<a id="order"></a>

### .order : number

The sort key that determines the order of this group relative to other uniform groups. Groups with a lower order are placed first. Shared groups typically use a lower order so they precede regular per-object groups.

Default is `1`.

<a id="shared"></a>

### .shared : boolean

Whether this uniform group node is shared or not.

Default is `false`.

<a id="updateType"></a>

### .updateType : string | null

The update type of the uniform group node.

Default is `null`.

**Overrides:** [Node#updateType](Node.md#updateType)

<a id="Methods"></a>

## Methods

<a id="deserialize"></a>

### .deserialize( data : Object )

Deserializes the uniform group node from a JSON object.

**data**

The object containing the serialized data.

**Overrides:** [Node#deserialize](Node.md#deserialize)

<a id="serialize"></a>

### .serialize( data : Object )

Serializes the uniform group node to a JSON object.

**data**

The object to store the serialized data.

**Overrides:** [Node#serialize](Node.md#serialize)

### .update()

Marks the uniform group node as needing an update. This will trigger the necessary updates in the rendering process.

**Overrides:** [Node#update](Node.md#update)

<a id="Source"></a>

## Source

[src/nodes/core/UniformGroupNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/UniformGroupNode.js)
