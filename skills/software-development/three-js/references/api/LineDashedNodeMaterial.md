> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineDashedNodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/LineDashedNodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="LineDashedNodeMaterial"></a>

# LineDashedNodeMaterial

Node material version of [LineDashedMaterial](LineDashedMaterial.md).

<a id="Constructor"></a>

## Constructor

### new LineDashedNodeMaterial( parameters : Object )

Constructs a new line dashed node material.

**parameters**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="dashOffset"></a>

### .dashOffset : number

The dash offset.

Default is `0`.

<a id="dashScaleNode"></a>

### .dashScaleNode : Node.<float>

The scale of dash materials is by default inferred from the `scale` property. This node property allows to overwrite the default and define the scale with a node instead.

If you don't want to overwrite the scale but modify the existing value instead, use [materialLineScale](TSL.md#materialLineScale).

Default is `null`.

<a id="dashSizeNode"></a>

### .dashSizeNode : Node.<float>

The dash size of dash materials is by default inferred from the `dashSize` property. This node property allows to overwrite the default and define the dash size with a node instead.

If you don't want to overwrite the dash size but modify the existing value instead, use [materialLineDashSize](TSL.md#materialLineDashSize).

Default is `null`.

<a id="gapSizeNode"></a>

### .gapSizeNode : Node.<float>

The gap size of dash materials is by default inferred from the `gapSize` property. This node property allows to overwrite the default and define the gap size with a node instead.

If you don't want to overwrite the gap size but modify the existing value instead, use [materialLineGapSize](TSL.md#materialLineGapSize).

Default is `null`.

<a id="isLineDashedNodeMaterial"></a>

### .isLineDashedNodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="offsetNode"></a>

### .offsetNode : Node.<float>

The offset of dash materials is by default inferred from the `dashOffset` property. This node property allows to overwrite the default and define the offset with a node instead.

If you don't want to overwrite the offset but modify the existing value instead, use [materialLineDashOffset](TSL.md#materialLineDashOffset).

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="setupVariants"></a>

### .setupVariants( builder : NodeBuilder )

Setups the dash specific node variables.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupVariants](NodeMaterial.md#setupVariants)

<a id="Source"></a>

## Source

[src/materials/nodes/LineDashedNodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/LineDashedNodeMaterial.js)
