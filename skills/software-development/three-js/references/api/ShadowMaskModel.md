> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowMaskModel.html.md) · [API online](https://threejs.org/docs/pages/ShadowMaskModel.html)

*Inheritance: LightingModel →*

<a id="ShadowMaskModel"></a>

# ShadowMaskModel

Represents lighting model for a shadow material. Used in [ShadowNodeMaterial](ShadowNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new ShadowMaskModel()

Constructs a new shadow mask model.

<a id="Properties"></a>

## Properties

<a id="shadowNode"></a>

### .shadowNode : Node

The shadow mask node.

<a id="Methods"></a>

## Methods

<a id="direct"></a>

### .direct( input : Object )

Only used to save the shadow mask.

**input**

The input data.

**Overrides:** [LightingModel#direct](LightingModel.md#direct)

<a id="finish"></a>

### .finish( builder : NodeBuilder )

Uses the shadow mask to produce the final color.

**builder**

The current node builder.

**Overrides:** [LightingModel#finish](LightingModel.md#finish)

<a id="Source"></a>

## Source

[src/nodes/functions/ShadowMaskModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/ShadowMaskModel.js)
