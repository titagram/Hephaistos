> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeMapNode.html.md) · [API online](https://threejs.org/docs/pages/CubeMapNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="CubeMapNode"></a>

# CubeMapNode

This node can be used to automatically convert environment maps in the equirectangular format into the cube map format.

<a id="Constructor"></a>

## Constructor

### new CubeMapNode( envNode : Node )

Constructs a new cube map node.

**envNode**

The node representing the environment map.

<a id="Properties"></a>

## Properties

<a id="envNode"></a>

### .envNode : Node

The node representing the environment map.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.RENDER` since the node updates the texture once per render in its [CubeMapNode#updateBefore](https://threejs.org/docs/pages/CubeMapNode.html#updateBefore) method.

Default is `'render'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="Source"></a>

## Source

[src/nodes/utils/CubeMapNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/CubeMapNode.js)
