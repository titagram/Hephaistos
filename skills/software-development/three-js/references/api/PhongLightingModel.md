> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PhongLightingModel.html.md) · [API online](https://threejs.org/docs/pages/PhongLightingModel.html)

*Inheritance: LightingModel → BasicLightingModel →*

<a id="PhongLightingModel"></a>

# PhongLightingModel

Represents the lighting model for a phong material. Used in [MeshPhongNodeMaterial](MeshPhongNodeMaterial.md).

<a id="Constructor"></a>

## Constructor

### new PhongLightingModel( specular : boolean )

Constructs a new phong lighting model.

**specular**

Whether specular is supported or not.

Default is `true`.

<a id="Properties"></a>

## Properties

<a id="specular"></a>

### .specular : boolean

Whether specular is supported or not. Set this to `false` if you are looking for a Lambert-like material meaning a material for non-shiny surfaces, without specular highlights.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="direct"></a>

### .direct( lightData : Object )

Implements the direct lighting. The specular portion is optional and can be controlled with the [PhongLightingModel#specular](#specular) flag.

**lightData**

The light data.

**Overrides:** [BasicLightingModel#direct](https://threejs.org/docs/pages/BasicLightingModel.html#direct)

<a id="indirect"></a>

### .indirect( builder : NodeBuilder )

Implements the indirect lighting.

**builder**

The current node builder.

**Overrides:** [BasicLightingModel#indirect](BasicLightingModel.md#indirect)

<a id="Source"></a>

## Source

[src/nodes/functions/PhongLightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/functions/PhongLightingModel.js)
