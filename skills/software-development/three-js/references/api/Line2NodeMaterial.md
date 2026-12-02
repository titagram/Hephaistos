> Three.js r187 · Core / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Line2NodeMaterial.html.md) · [API online](https://threejs.org/docs/pages/Line2NodeMaterial.html)

*Inheritance: EventDispatcher → Material → NodeMaterial →*

<a id="Line2NodeMaterial"></a>

# Line2NodeMaterial

This node material can be used to render lines with a size larger than one by representing them as instanced meshes.

<a id="Constructor"></a>

## Constructor

### new Line2NodeMaterial( parameters : Object )

Constructs a new node material for wide line rendering.

**parameters**

The configuration parameter.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="alphaToCoverage"></a>

### .alphaToCoverage : boolean

Whether alpha to coverage should be used or not.

Default is `true`.

**Overrides:** [NodeMaterial#alphaToCoverage](https://threejs.org/docs/pages/NodeMaterial.html#alphaToCoverage)

<a id="blending"></a>

### .blending : number

Blending is set to `NoBlending` since transparency is not supported, yet.

Default is `0`.

**Overrides:** [NodeMaterial#blending](https://threejs.org/docs/pages/NodeMaterial.html#blending)

<a id="dashOffset"></a>

### .dashOffset : number

The dash offset.

Default is `0`.

<a id="dashScaleNode"></a>

### .dashScaleNode : Node.<float>

Defines the dash scale.

Default is `null`.

<a id="dashSizeNode"></a>

### .dashSizeNode : Node.<float>

Defines the dash size.

Default is `null`.

<a id="dashed"></a>

### .dashed : boolean

Whether the lines should be dashed or not.

Default is `false`.

<a id="gapSizeNode"></a>

### .gapSizeNode : Node.<float>

Defines the gap size.

Default is `null`.

<a id="isLine2NodeMaterial"></a>

### .isLine2NodeMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="lineColorNode"></a>

### .lineColorNode : Node.<vec3>

Defines the lines color.

**Deprecated:** since r185. Use [NodeMaterial#colorNode](NodeMaterial.md#colorNode) instead.

<a id="offsetNode"></a>

### .offsetNode : Node.<float>

Defines the offset.

Default is `null`.

<a id="vertexColors"></a>

### .vertexColors : boolean

Whether vertex colors should be used or not.

Default is `false`.

**Overrides:** [NodeMaterial#vertexColors](https://threejs.org/docs/pages/NodeMaterial.html#vertexColors)

<a id="worldUnits"></a>

### .worldUnits : boolean

Whether the lines should sized in world units or not. When set to `false` the unit is pixel.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="setupDiffuseColor"></a>

### .setupDiffuseColor( builder : NodeBuilder )

Setups the diffuse color of the line material in the fragment stage. Overrides the base setup to incorporate line/dash rendering and blending.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupDiffuseColor](NodeMaterial.md#setupDiffuseColor)

<a id="setupPosition"></a>

### .setupPosition( builder : NodeBuilder ) : Node.<vec3>

Setups the position of the expanded fat line vertex in local space.

**builder**

The current node builder.

**Overrides:** [NodeMaterial#setupPosition](NodeMaterial.md#setupPosition)

**Returns:** The position of the fat line vertex in local space.

<a id="Source"></a>

## Source

[src/materials/nodes/Line2NodeMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/materials/nodes/Line2NodeMaterial.js)
