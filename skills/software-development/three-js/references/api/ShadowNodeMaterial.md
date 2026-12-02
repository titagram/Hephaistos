> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/ShadowNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="ShadowNodeMaterial"></a>

# ShadowNodeMaterial

Node material version of [ShadowMaterial](ShadowMaterial.md).

<a id="Constructor"></a>

## Constructor

### new ShadowNodeMaterial( parameters : Object )

Constructs a new shadow node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="isShadowNodeMaterial"></a>

### .isShadowNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lights"></a>

### .lights : boolean

Set to `true` because so it's possible to implement the shadow mask effect.

Default is `true`.

**Overrides:** [NodeMaterial#lights](NodeMaterial.md#lights)

<a id="transparent"></a>

### .transparent : boolean

Overwritten since shadow materials are transparent by default.

Default is `true`.

**Overrides:** [NodeMaterial#transparent](https://threejs.org/docs/pages/NodeMaterial.html#transparent)

<a id="Methods"></a>

## Methods

<a id="setupLightingModel"></a>

### .setupLightingModel() : ShadowMaskModel

Setups the lighting model.

**Overrides:** [NodeMaterial#setupLightingModel](NodeMaterial.md#setupLightingModel)

**Returns:** The lighting model.

<a id="Source"></a>

## Source

[src/materials/nodes/ShadowNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/ShadowNodeMaterial.js)
