> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshStandardNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshStandardNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshStandardNodeMaterial"></a>

# MeshStandardNodeMaterial

Node material version of [MeshStandardMaterial](MeshStandardMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshStandardNodeMaterial( parameters : Object )

Constructs a new mesh standard node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="emissiveNode"></a>

### .emissiveNode : Node.<vec3>

The emissive color of standard materials is by default inferred from the `emissive`, `emissiveIntensity` and `emissiveMap` properties. This node property allows to overwrite the default and define the emissive color with a node instead.

If you don't want to overwrite the emissive color but modify the existing value instead, use [materialEmissive](TSL.md#materialEmissive).

Default is `null`.

<a id="isMeshStandardNodeMaterial"></a>

### .isMeshStandardNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Set to `true` because standard materials react on lights.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

<a id="metalnessNode"></a>

### .metalnessNode : Node.<float>

The metalness of standard materials is by default inferred from the `metalness`, and `metalnessMap` properties. This node property allows to overwrite the default and define the metalness with a node instead.

If you don't want to overwrite the metalness but modify the existing value instead, use [materialMetalness](TSL.md#materialMetalness).

Default is `null`.

<a id="roughnessNode"></a>

### .roughnessNode : Node.<float>

The roughness of standard materials is by default inferred from the `roughness`, and `roughnessMap` properties. This node property allows to overwrite the default and define the roughness with a node instead.

If you don't want to overwrite the roughness but modify the existing value instead, use [materialRoughness](TSL.md#materialRoughness).

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setupEnvironment"></a>

### .setupEnvironment( builder : NodeBuilder ) : EnvironmentNode.<vec3>

Overwritten since this type of material uses [EnvironmentNode](EnvironmentNode.md) to implement the PBR (PMREM based) environment mapping. Besides, the method honors `Scene.environment`.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupEnvironment](NodeMaterial.md#setupEnvironment)

**Returns:** The environment node.

<a id="setupLightingModel"></a>

### .setupLightingModel() : PhysicalLightingModel

Setups the lighting model.

**Overrides:** [NodeMaterial#setupLightingModel](NodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="setupSpecular"></a>

### .setupSpecular()

Setups the specular related node variables.

<a id="setupVariants"></a>

### .setupVariants( builder : NodeBuilder )

Setups the standard specific node variables.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupVariants](NodeMaterial.md#setupVariants)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshStandardNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshStandardNodeMaterial.js)
