> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ComputeBuiltinNode.html.md) · [API online](https://threejs.org/docs/pages/ComputeBuiltinNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ComputeBuiltinNode"></a>

# ComputeBuiltinNode

`ComputeBuiltinNode` represents a compute-scope builtin value that expose information about the currently running dispatch and/or the device it is running on.

This node can only be used with a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new ComputeBuiltinNode( builtinName : string, nodeType : string )

Constructs a new compute builtin node.

**builtinName**

The built-in name.

**nodeType**

The node type.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

This method is overwritten since the node type is simply derived from `nodeType`..

**builder**

The current node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

**Returns:** The node type.

<a id="getBuiltinName"></a>

### .getBuiltinName( builder : NodeBuilder ) : string

Returns the builtin name.

**builder**

The current node builder.

**Returns:** The builtin name.

<a id="getHash"></a>

### .getHash( builder : NodeBuilder ) : string

This method is overwritten since hash is derived from the built-in name.

**builder**

The current node builder.

**Overrides:** [Node#getHash](Node.md#getHash)

**Returns:** The hash.

<a id="hasBuiltin"></a>

### .hasBuiltin( builder : NodeBuilder ) : boolean

Whether the current node builder has the builtin or not.

**builder**

The current node builder.

**Returns:** Whether the builder has the builtin or not.

<a id="setBuiltinName"></a>

### .setBuiltinName( builtinName : string ) : ComputeBuiltinNode

Sets the builtin name.

**builtinName**

The built-in name.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/ComputeBuiltinNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/ComputeBuiltinNode.js)
