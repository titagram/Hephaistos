> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BasicLightingModel.html.md) · [API online](https://threejs.org/docs/pages/BasicLightingModel.html)

*Inheritance: LightingModel →*

<a id="BasicLightingModel"></a>

# BasicLightingModel

Represents the lighting model for unlit materials. The only light contribution is baked indirect lighting modulated with ambient occlusion and the material's diffuse color. Environment mapping is supported. Used in [MeshBasicNodeMaterial](MeshBasicNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new BasicLightingModel()

Constructs a new basic lighting model.

<a id="Methods"></a>

## Methods

<a id="finish"></a>

### .finish( builder : NodeBuilder )

Implements the environment mapping.

**builder**

The current node builder.

**Overrides:** [LightingModel#finish](LightingModel.md#finish)

<a id="indirect"></a>

### .indirect( builder : NodeBuilder )

Implements the baked indirect lighting with its modulation.

**builder**

The current node builder.

**Overrides:** [LightingModel#indirect](LightingModel.md#indirect)

<a id="Source"></a>

## Source

[src/nodes/functions/BasicLightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/BasicLightingModel.js)
