> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SampleNode.html.md) · [API online](https://threejs.org/docs/pages/SampleNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SampleNode"></a>

# SampleNode

Class representing a node that samples a value using a provided callback function.

<a id="Constructor"></a>

## Constructor

### new SampleNode( callback : function, uvNode : Node.<vec2> )

Creates an instance of SampleNode.

**callback**

The function to be called when sampling. Should accept a UV node and return a value.

**uvNode**

The UV node to be used in the texture sampling.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isSampleNode"></a>

### .isSampleNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="uvNode"></a>

### .uvNode : Node.<(vec2|vec3)>

Represents the texture coordinates.

Default is `null`.

## Static Properties

<a id="type"></a>

### .type : string (readonly)

Returns the type of the node.

<a id="Methods"></a>

## Methods

<a id="sample"></a>

### .sample( uv : Node.<vec2> ) : Node

Calls the callback function with the provided UV node.

**uv**

The UV node or value to be passed to the callback.

**Returns:** The result of the callback function.

<a id="setup"></a>

### .setup() : Node

Sets up the node by sampling with the default UV accessor.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The result of the callback function when called with the UV node.

<a id="Source"></a>

## Source

[src/nodes/utils/SampleNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/SampleNode.js)
