> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshToonNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshToonNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshToonNodeMaterial"></a>

# MeshToonNodeMaterial

Node material version of [MeshToonMaterial](MeshToonMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshToonNodeMaterial( parameters : Object )

Constructs a new mesh toon node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="emissiveNode"></a>

### .emissiveNode : Node.<vec3>

The emissive color of toon materials is by default inferred from the `emissive`, `emissiveIntensity` and `emissiveMap` properties. This node property allows to overwrite the default and define the emissive color with a node instead.

If you don't want to overwrite the emissive color but modify the existing value instead, use [materialEmissive](TSL.md#materialEmissive).

Default is `null`.

<a id="isMeshToonNodeMaterial"></a>

### .isMeshToonNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Set to `true` because toon materials react on lights.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

<a id="Methods"></a>

## Methods

<a id="setupLightingModel"></a>

### .setupLightingModel() : ToonLightingModel

Setups the lighting model.

**Overrides:** [NodeMaterial#setupLightingModel](NodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="Source"></a>

## Source

[src/materials/nodes/MeshToonNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshToonNodeMaterial.js)
