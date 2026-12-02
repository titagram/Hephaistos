> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PMREMNode.html.md) · [API online](https://threejs.org/docs/pages/PMREMNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="PMREMNode"></a>

# PMREMNode

This node represents a PMREM which is a special type of preprocessed environment map intended for PBR materials.

## Code Example

```js
const material = new MeshStandardNodeMaterial();
material.envNode = pmremTexture( envMap );
```

<a id="Constructor"></a>

## Constructor

### new PMREMNode( value : Texture, uvNode : Node.<vec3>, levelNode : Node.<float> )

Constructs a new PMREM node.

**value**

The input texture.

**uvNode**

The uv node.

Default is `null`.

**levelNode**

The level node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="levelNode"></a>

### .levelNode : Node.<float>

The level node.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.RENDER`.

Default is `'render'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="uvNode"></a>

### .uvNode : Node.<vec3>

The uv node.

<a id="value"></a>

### .value : Texture

The node's texture value.

<a id="Methods"></a>

## Methods

<a id="updateFromTexture"></a>

### .updateFromTexture( texture : Texture )

Uses the given PMREM texture to update internal values.

**texture**

The PMREM texture.

<a id="Source"></a>

## Source

[src/nodes/pmrem/PMREMNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/pmrem/PMREMNode.js)
