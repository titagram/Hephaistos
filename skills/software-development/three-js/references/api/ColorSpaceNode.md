> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ColorSpaceNode.html.md) · [API online](https://threejs.org/docs/pages/ColorSpaceNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="ColorSpaceNode"></a>

# ColorSpaceNode

This node represents a color space conversion. Meaning it converts a color value from a source to a target color space.

<a id="Constructor"></a>

## Constructor

### new ColorSpaceNode( colorNode : Node, source : string, target : string )

Constructs a new color space node.

**colorNode**

Represents the color to convert.

**source**

The source color space.

**target**

The target color space.

<a id="Properties"></a>

## Properties

<a id="colorNode"></a>

### .colorNode : Node

Represents the color to convert.

<a id="source"></a>

### .source : string

The source color space.

<a id="target"></a>

### .target : string

The target color space.

<a id="Methods"></a>

## Methods

<a id="resolveColorSpace"></a>

### .resolveColorSpace( builder : NodeBuilder, colorSpace : string ) : string

This method resolves the constants `WORKING_COLOR_SPACE` and `OUTPUT_COLOR_SPACE` based on the current configuration of the color management and renderer.

**builder**

The current node builder.

**colorSpace**

The color space to resolve.

**Returns:** The resolved color space.

<a id="Source"></a>

## Source

[src/nodes/display/ColorSpaceNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/ColorSpaceNode.js)
