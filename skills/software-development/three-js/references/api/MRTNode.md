> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MRTNode.html.md) · [API online](https://threejs.org/docs/pages/MRTNode.html)

*Inheritance: EventDispatcher → Node → OutputStructNode →*

<a id="MRTNode"></a>

# MRTNode

This node can be used setup a MRT context for rendering. A typical MRT setup for post-processing is shown below:

The MRT output is defined as a dictionary.

## Code Example

```js
const mrtNode = mrt( {
  output: output,
  normal: normalView
} ) ;
```

<a id="Constructor"></a>

## Constructor

### new MRTNode( outputNodes : Object.<string, Node> )

Constructs a new output struct node.

**outputNodes**

The MRT outputs.

<a id="Properties"></a>

## Properties

<a id="blendModes"></a>

### .blendModes : Object.<string, BlendMode>

A dictionary storing the blend modes for each output.

<a id="clearColors"></a>

### .clearColors : Object.<string, Color4>

A dictionary storing the clear colors for each output.

<a id="isMRTNode"></a>

### .isMRTNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="outputNodes"></a>

### .outputNodes : Object.<string, Node>

A dictionary representing the MRT outputs. The key is the name of the output, the value the node which produces the output result.

<a id="Methods"></a>

## Methods

<a id="get"></a>

### .get( name : string ) : Node

Returns the output node for the given name.

**name**

The name of the output.

**Returns:** The output node.

<a id="getBlendMode"></a>

### .getBlendMode( name : string ) : BlendMode

Returns the blend mode for the given output name.

**name**

The name of the output.

**Returns:** The blend mode.

<a id="getClearColor"></a>

### .getClearColor( name : string ) : Color4

Returns the clear color for the given output name.

**name**

The name of the output.

**Returns:** The clear color. Returns `null` if no clear color is defined which means the renderer's default clear policy is applied.

<a id="has"></a>

### .has( name : string ) : NodeBuilder

Returns `true` if the MRT node has an output with the given name.

**name**

The name of the output.

**Returns:** Whether the MRT node has an output for the given name or not.

<a id="merge"></a>

### .merge( mrtNode : MRTNode ) : MRTNode

Merges the outputs of the given MRT node with the outputs of this node.

**mrtNode**

The MRT to merge.

**Returns:** A new MRT node with merged outputs..

<a id="setBlendMode"></a>

### .setBlendMode( name : string, blend : BlendMode ) : MRTNode

Sets the blend mode for the given output name.

**name**

The name of the output.

**blend**

The blending mode.

**Returns:** The current MRT node.

<a id="setClearColor"></a>

### .setClearColor( name : string, color : number | string | Color, alpha : number ) : MRTNode

Sets the clear color for the given output name.

**name**

The name of the output.

**color**

The clear color.

**alpha**

The clear alpha.

Default is `1`.

**Returns:** The current MRT node.

<a id="Source"></a>

## Source

[src/nodes/core/MRTNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/MRTNode.js)
