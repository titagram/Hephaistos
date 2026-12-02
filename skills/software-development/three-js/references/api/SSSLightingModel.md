> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SSSLightingModel.html.md) · [API online](https://threejs.org/docs/pages/SSSLightingModel.html)

*Inheritance: LightingModel → PhysicalLightingModel →*

<a id="SSSLightingModel"></a>

# SSSLightingModel

Represents the lighting model for [MeshSSSNodeMaterial](MeshSSSNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new SSSLightingModel( clearcoat : boolean, sheen : boolean, iridescence : boolean, anisotropy : boolean, transmission : boolean, dispersion : boolean, sss : boolean )

Constructs a new physical lighting model.

**clearcoat**

Whether clearcoat is supported or not.

Default is `false`.

**sheen**

Whether sheen is supported or not.

Default is `false`.

**iridescence**

Whether iridescence is supported or not.

Default is `false`.

**anisotropy**

Whether anisotropy is supported or not.

Default is `false`.

**transmission**

Whether transmission is supported or not.

Default is `false`.

**dispersion**

Whether dispersion is supported or not.

Default is `false`.

**sss**

Whether SSS is supported or not.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="useSSS"></a>

### .useSSS : boolean

Whether the lighting model should use SSS or not.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="direct"></a>

### .direct( input : Object, builder : NodeBuilder )

Extends the default implementation with a SSS term.

Reference: [Approximating Translucency for a Fast, Cheap and Convincing Subsurface Scattering Look](https://colinbarrebrisebois.com/2011/03/07/gdc-2011-approximating-translucency-for-a-fast-cheap-and-convincing-subsurface-scattering-look/)

**input**

The input data.

**builder**

The current node builder.

**Overrides:** [PhysicalLightingModel#direct](PhysicalLightingModel.md#direct)

<a id="Source"></a>

## Source

[src/materials/nodes/MeshSSSNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/MeshSSSNodeMaterial.js)
