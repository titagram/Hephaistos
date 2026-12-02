> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VaryingNode.html.md) · [API online](https://threejs.org/docs/pages/VaryingNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="VaryingNode"></a>

# VaryingNode

Class for representing shader varyings as nodes. Varyings are create from existing nodes like the following:

## Code Example

```js
const positionLocal = positionGeometry.toVarying( 'vPositionLocal' );
```

<a id="Constructor"></a>

## Constructor

### new VaryingNode( node : Node, name : string )

Constructs a new varying node.

**node**

The node for which a varying should be created.

**name**

The name of the varying in the shader.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="global"></a>

### .global : boolean

This flag is used for global cache.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="interpolationSampling"></a>

### .interpolationSampling : string

The interpolation sampling type of varying data.

Default is `null`.

<a id="interpolationType"></a>

### .interpolationType : string

The interpolation type of the varying data.

Default is `null`.

<a id="isVaryingNode"></a>

### .isVaryingNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the varying in the shader. If no name is defined, the node system auto-generates one.

Default is `null`.

**Overrides:** [Node#name](Node.md#name)

<a id="node"></a>

### .node : Node

The node for which a varying should be created.

<a id="Methods"></a>

## Methods

<a id="setInterpolation"></a>

### .setInterpolation( type : string, sampling : string ) : VaryingNode

Defines the interpolation type of the varying.

**type**

The interpolation type.

**sampling**

The interpolation sampling type

Default is `null`.

**Returns:** A reference to this node.

<a id="setupVarying"></a>

### .setupVarying( builder : NodeBuilder ) : NodeVarying

This method performs the setup of a varying node with the current node builder.

**builder**

The current node builder.

**Returns:** The node varying from the node builder.

<a id="Source"></a>

## Source

[src/nodes/core/VaryingNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/VaryingNode.js)
