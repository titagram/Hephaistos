> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshLambertNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshLambertNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshLambertNodeMaterial"></a>

# MeshLambertNodeMaterial

Node material version of [MeshLambertMaterial](MeshLambertMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshLambertNodeMaterial( parameters : Object )

Constructs a new mesh lambert node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="emissiveNode"></a>

### .emissiveNode : Node.<vec3>

The emissive color of lambert materials is by default inferred from the `emissive`, `emissiveIntensity` and `emissiveMap` properties. This node property allows to overwrite the default and define the emissive color with a node instead.

If you don't want to overwrite the emissive color but modify the existing value instead, use [materialEmissive](TSL.md#materialEmissive).

Default is `null`.

<a id="isMeshLambertNodeMaterial"></a>

### .isMeshLambertNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Set to `true` because lambert materials react on lights.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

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

<a id="Source"></a>

## Source

[src/materials/nodes/MeshLambertNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshLambertNodeMaterial.js)
