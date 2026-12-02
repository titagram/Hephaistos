> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MeshMatcapNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/MeshMatcapNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="MeshMatcapNodeMaterial"></a>

# MeshMatcapNodeMaterial

Node material version of [MeshMatcapMaterial](MeshMatcapMaterial.md).

<a id="Constructor"></a>

## Constructor

### new MeshMatcapNodeMaterial( parameters : Object )

Constructs a new mesh normal node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="isMeshMatcapNodeMaterial"></a>

### .isMeshMatcapNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="setupVariants"></a>

### .setupVariants( builder : NodeBuilder )

Setups the matcap specific node variables.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupVariants](NodeMaterial.md#setupVariants)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshMatcapNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshMatcapNodeMaterial.js)
