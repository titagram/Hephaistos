> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VolumeNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/VolumeNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="VolumeNodeMaterial"></a>

# VolumeNodeMaterial

Volume node material.

<a id="Constructor"></a>

## Constructor

### new VolumeNodeMaterial( parameters : Object )

Constructs a new volume node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="isVolumeNodeMaterial"></a>

### .isVolumeNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="offsetNode"></a>

### .offsetNode : Node.<float>

Offsets the distance a ray has been traveled through a volume. Can be used to implement dithering to reduce banding.

Default is `null`.

<a id="scatteringNode"></a>

### .scatteringNode : function | FunctionNode.<vec4>

Node used for scattering calculations.

Default is `null`.

<a id="steps"></a>

### .steps : number

Number of steps used for raymarching.

Default is `25`.

<a id="Source"></a>

## Source

[src/materials/nodes/VolumeNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/VolumeNodeMaterial.js)
