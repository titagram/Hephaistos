> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VertexColorNode.html.md) · [API online](https://threejs.org/docs/pages/VertexColorNode.html)

*Inheritance: EventDispatcher → Node → AttributeNode →*

<a id="VertexColorNode"></a>

# VertexColorNode

An attribute node for representing vertex colors.

<a id="Constructor"></a>

## Constructor

### new VertexColorNode( index : number )

Constructs a new vertex color node.

**index**

The attribute index.

<a id="Properties"></a>

## Properties

<a id="index"></a>

### .index : number

The attribute index to enable more than one sets of vertex colors.

Default is `0`.

<a id="isVertexColorNode"></a>

### .isVertexColorNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="getAttributeName"></a>

### .getAttributeName( builder : NodeBuilder ) : string

Overwrites the default implementation by honoring the attribute index.

**builder**

The current node builder.

**Overrides:** [AttributeNode#getAttributeName](AttributeNode.md#getAttributeName)

**Returns:** The attribute name.

<a id="Source"></a>

## Source

[src/nodes/accessors/VertexColorNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/VertexColorNode.js)
