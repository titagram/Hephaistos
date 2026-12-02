> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ToonLightingModel.html.md) · [API online](https://threejs.org/docs/pages/ToonLightingModel.html)

*Inheritance: LightingModel →*

<a id="ToonLightingModel"></a>

# ToonLightingModel

Represents the lighting model for a toon material. Used in [MeshToonNodeMaterial](MeshToonNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new ToonLightingModel()

<a id="Methods"></a>

## Methods

<a id="direct"></a>

### .direct( lightData : Object, builder : NodeBuilder )

Implements the direct lighting. Instead of using a conventional smooth irradiance, the irradiance is reduced to a small number of discrete shades to create a comic-like, flat look.

**lightData**

The light data.

**builder**

The current node builder.

**Overrides:** [LightingModel#direct](LightingModel.md#direct)

<a id="indirect"></a>

### .indirect( builder : NodeBuilder )

Implements the indirect lighting.

**builder**

The current node builder.

**Overrides:** [LightingModel#indirect](LightingModel.md#indirect)

<a id="Source"></a>

## Source

[src/nodes/functions/ToonLightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/ToonLightingModel.js)
