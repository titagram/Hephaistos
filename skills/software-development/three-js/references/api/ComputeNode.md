> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ComputeNode.html.md) · [API online](https://threejs.org/docs/pages/ComputeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ComputeNode"></a>

# ComputeNode

Represents a compute shader node.

<a id="Constructor"></a>

## Constructor

### new ComputeNode( computeNode : Node, workgroupSize : Array.<number> )

Constructs a new compute node.

**computeNode**

The node that defines the compute shader logic.

**workgroupSize**

An array defining the X, Y, and Z dimensions of the workgroup for compute shader execution.

<a id="Properties"></a>

## Properties

<a id="computeNode"></a>

### .computeNode : Node

The node that defines the compute shader logic.

<a id="count"></a>

### .count : number | Array.<number>

The total number of threads (invocations) to execute. If it is a number, it will be used to automatically generate bounds checking against `instanceIndex`.

<a id="countNode"></a>

### .countNode : UniformNode

A uniform node holding the dispatch count for bounds checking. Created automatically when `count` is a number.

<a id="dispatchSize"></a>

### .dispatchSize : number | Array.<number>

The dispatch size for workgroups on X, Y, and Z axes. Used directly if `count` is not provided.

<a id="isComputeNode"></a>

### .isComputeNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name or label of the uniform.

Default is `''`.

**Overrides:** [Node#name](Node.md#name)

<a id="onInitFunction"></a>

### .onInitFunction : function

A callback executed when the compute node finishes initialization.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node computes once per frame.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="version"></a>

### .version : number

The version of the node.

**Overrides:** [Node#version](Node.md#version)

<a id="workgroupSize"></a>

### .workgroupSize : Array.<number>

An array defining the X, Y, and Z dimensions of the workgroup for compute shader execution.

Default is `[ 64 ]`.

<a id="Methods"></a>

## Methods

<a id="getUpdateBeforeType"></a>

### .getUpdateBeforeType( frame : NodeFrame ) : NodeUpdateType

Returns the update type of [Node#updateBefore](Node.md#updateBefore).

**frame**

The current node frame.

**Overrides:** [Node#getUpdateBeforeType](Node.md#getUpdateBeforeType)

**Returns:** The update type.

<a id="label"></a>

### .label( name : string ) : ComputeNode

Sets the [ComputeNode#name](#name) property.

**name**

The name of the uniform.

**Deprecated:** Yes

**Returns:** A reference to this node.

<a id="onInit"></a>

### .onInit( callback : function ) : ComputeNode

Sets the callback to run during initialization.

**callback**

The callback function.

**Returns:** A reference to this node.

<a id="setName"></a>

### .setName( name : string ) : ComputeNode

Sets the [ComputeNode#name](#name) property.

**name**

The name of the uniform.

**Returns:** A reference to this node.

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

The method execute the compute for this node.

**frame**

A reference to the current node frame.

**Overrides:** [Node#updateBefore](Node.md#updateBefore)

<a id="Source"></a>

## Source

[src/nodes/gpgpu/ComputeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/ComputeNode.js)
