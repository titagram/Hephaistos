> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ToneMappingNode.html.md) · [API online](https://threejs.org/docs/pages/ToneMappingNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ToneMappingNode"></a>

# ToneMappingNode

This node represents a tone mapping operation.

<a id="Constructor"></a>

## Constructor

### new ToneMappingNode( toneMapping : number, exposureNode : Node, colorNode : Node )

Constructs a new tone mapping node.

**toneMapping**

The tone mapping type.

**exposureNode**

The tone mapping exposure.

**colorNode**

The color node to process.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="colorNode"></a>

### .colorNode : Node

Represents the color to process.

Default is `null`.

<a id="exposureNode"></a>

### .exposureNode : Node

The tone mapping exposure.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="customCacheKey"></a>

### .customCacheKey() : number

Overwrites the default `customCacheKey()` implementation by including the tone mapping type into the cache key.

**Overrides:** [Node#customCacheKey](Node.md#customCacheKey)

**Returns:** The hash.

<a id="getToneMapping"></a>

### .getToneMapping() : number

Gets the tone mapping type.

**Returns:** The tone mapping type.

<a id="setToneMapping"></a>

### .setToneMapping( value : number ) : ToneMappingNode

Sets the tone mapping type.

**value**

The tone mapping type.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/display/ToneMappingNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ToneMappingNode.js)
