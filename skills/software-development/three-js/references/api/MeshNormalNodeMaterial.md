> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshNormalNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshNormalNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshNormalNodeMaterial"></a>

# MeshNormalNodeMaterial

Node material version of [MeshNormalMaterial](MeshNormalMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshNormalNodeMaterial( parameters : Object )

Constructs a new mesh normal node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="isMeshNormalNodeMaterial"></a>

### .isMeshNormalNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="setupDiffuseColor"></a>

### .setupDiffuseColor()

Overwrites the default implementation by computing the diffuse color based on the normal data.

**Overrides:** [NodeMaterial#setupDiffuseColor](NodeMaterial.md#setupDiffuseColor)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshNormalNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshNormalNodeMaterial.js)
