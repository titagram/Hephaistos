> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WorkgroupInfoNode.html.md) · [API online](https://threejs.org/docs/pages/WorkgroupInfoNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="WorkgroupInfoNode"></a>

# WorkgroupInfoNode

A node allowing the user to create a 'workgroup' scoped buffer within the context of a compute shader. Typically, workgroup scoped buffers are created to hold data that is transferred from a global storage scope into a local workgroup scope. For invocations within a workgroup, data access speeds on 'workgroup' scoped buffers can be significantly faster than similar access operations on globally accessible storage buffers.

This node can only be used with a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new WorkgroupInfoNode( scope : string, bufferType : string, bufferCount : number )

Constructs a new workgroup info node.

**scope**

The address space the buffer is scoped to. Currently only `'Workgroup'` is used.

**bufferType**

The data type of a 'workgroup' scoped buffer element.

**bufferCount**

The number of elements in the buffer.

Default is `0`.

<a id="Properties"></a>

## Properties

<a id="bufferCount"></a>

### .bufferCount : number

The buffer count.

Default is `0`.

<a id="bufferType"></a>

### .bufferType : string

The buffer type.

<a id="elementType"></a>

### .elementType : string

The data type of the array buffer.

<a id="isAtomic"></a>

### .isAtomic : boolean

Whether the node is atomic or not.

Default is `false`.

<a id="isWorkgroupInfoNode"></a>

### .isWorkgroupInfoNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the workgroup scoped buffer.

Default is `''`.

**Overrides:** [Node#name](Node.md#name)

<a id="scope"></a>

### .scope : string

The address space the buffer is scoped to. Currently only `'Workgroup'` is used.

<a id="Methods"></a>

## Methods

<a id="element"></a>

### .element( indexNode : IndexNode ) : WorkgroupInfoElementNode

This method can be used to access elements via an index node.

**indexNode**

indexNode.

**Returns:** A reference to an element.

<a id="getElementType"></a>

### .getElementType() : string

The data type of the array buffer.

**Overrides:** [Node#getElementType](Node.md#getElementType)

**Returns:** The element type.

<a id="getInputType"></a>

### .getInputType( builder : NodeBuilder ) : string

Overwrites the default implementation since the input type is inferred from the scope.

**builder**

The current node builder.

**Returns:** The input type.

<a id="label"></a>

### .label( name : string ) : WorkgroupInfoNode

Sets the name/label of this node.

**name**

The name to set.

**Deprecated:** Yes

**Returns:** A reference to this node.

<a id="setAtomic"></a>

### .setAtomic( value : boolean ) : WorkgroupInfoNode

Defines whether the node is atomic or not.

**value**

The atomic flag.

**Returns:** A reference to this node.

<a id="setName"></a>

### .setName( name : string ) : WorkgroupInfoNode

Sets the name of this node.

**name**

The name to set.

**Returns:** A reference to this node.

<a id="setScope"></a>

### .setScope( scope : string ) : WorkgroupInfoNode

Sets the scope of this node.

**scope**

The scope to set.

**Returns:** A reference to this node.

<a id="toAtomic"></a>

### .toAtomic() : WorkgroupInfoNode

Convenience method for making this node atomic.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/WorkgroupInfoNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/WorkgroupInfoNode.js)
