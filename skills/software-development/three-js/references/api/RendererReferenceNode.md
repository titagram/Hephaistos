> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RendererReferenceNode.html.md) · [API online](https://threejs.org/docs/pages/RendererReferenceNode.html)

*Inheritance: EventDispatcher → Node → ReferenceBaseNode →*

<a id="RendererReferenceNode"></a>

# RendererReferenceNode

This node is a special type of reference node which is intended for linking renderer properties with node values.

When changing `renderer.toneMappingExposure`, the node value of `exposureNode` will automatically be updated.

## Code Example

```js
const exposureNode = rendererReference( 'toneMappingExposure', 'float', renderer );
```

<a id="Constructor"></a>

## Constructor

### new RendererReferenceNode( property : string, inputType : string, renderer : Renderer )

Constructs a new renderer reference node.

**property**

The name of the property the node refers to.

**inputType**

The uniform type that should be used to represent the property value.

**renderer**

The renderer the property belongs to. When no renderer is set, the node refers to the renderer of the current state.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="renderer"></a>

### .renderer : Renderer

The renderer the property belongs to. When no renderer is set, the node refers to the renderer of the current state.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="updateReference"></a>

### .updateReference( state : NodeFrame | NodeBuilder ) : Object

Updates the reference based on the given state. The state is only evaluated [RendererReferenceNode#renderer](#renderer) is not set.

**state**

The current state.

**Overrides:** [ReferenceBaseNode#updateReference](ReferenceBaseNode.md#updateReference)

**Returns:** The updated reference.

<a id="Source"></a>

## Source

[src/nodes/accessors/RendererReferenceNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/RendererReferenceNode.js)
