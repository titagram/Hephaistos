> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshPhongNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshPhongNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshPhongNodeMaterial"></a>

# MeshPhongNodeMaterial

Node material version of [MeshPhongMaterial](MeshPhongMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshPhongNodeMaterial( parameters : Object )

Constructs a new mesh lambert node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="emissiveNode"></a>

### .emissiveNode : Node.<vec3>

The emissive color of phong materials is by default inferred from the `emissive`, `emissiveIntensity` and `emissiveMap` properties. This node property allows to overwrite the default and define the emissive color with a node instead.

If you don't want to overwrite the emissive color but modify the existing value instead, use [materialEmissive](TSL.md#materialEmissive).

Default is `null`.

<a id="isMeshPhongNodeMaterial"></a>

### .isMeshPhongNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Set to `true` because phong materials react on lights.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

<a id="shininessNode"></a>

### .shininessNode : Node.<float>

The shininess of phong materials is by default inferred from the `shininess` property. This node property allows to overwrite the default and define the shininess with a node instead.

If you don't want to overwrite the shininess but modify the existing value instead, use [materialShininess](TSL.md#materialShininess).

Default is `null`.

<a id="specularNode"></a>

### .specularNode : Node.<vec3>

The specular color of phong materials is by default inferred from the `specular` property. This node property allows to overwrite the default and define the specular color with a node instead.

If you don't want to overwrite the specular color but modify the existing value instead, use [materialSpecular](TSL.md#materialSpecular).

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setupEnvironment"></a>

### .setupEnvironment( builder : NodeBuilder ) : BasicEnvironmentNode.<vec3>

Overwritten since this type of material uses [BasicEnvironmentNode](BasicEnvironmentNode.md) to implement the default environment mapping.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupEnvironment](NodeMaterial.md#setupEnvironment)

**Returns:** The environment node.

<a id="setupLightingModel"></a>

### .setupLightingModel() : PhongLightingModel

Setups the lighting model.

**Overrides:** [NodeMaterial#setupLightingModel](NodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="setupVariants"></a>

### .setupVariants( builder : NodeBuilder )

Setups the phong specific node variables.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupVariants](NodeMaterial.md#setupVariants)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshPhongNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshPhongNodeMaterial.js)
