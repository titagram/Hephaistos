> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BasicLightMapNode.html.md) · [API online](https://threejs.org/docs/pages/BasicLightMapNode.html)

*Inheritance: EventDispatcher → Node → LightingNode →*

<a id="BasicLightMapNode"></a>

# BasicLightMapNode

A specific version of [IrradianceNode](IrradianceNode.md) that is only relevant for [MeshBasicNodeMaterial](MeshBasicNodeMaterial.md). Since the material is unlit, it requires a special scaling factor for the light map.

<a id="Constructor"></a>

## Constructor

### new BasicLightMapNode( lightMapNode : Node.<vec3> )

Constructs a new basic light map node.

**lightMapNode**

The light map node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="lightMapNode"></a>

### .lightMapNode : Node.<vec3>

The light map node.

<a id="Source"></a>

## Source

[src/nodes/lighting/BasicLightMapNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/lighting/BasicLightMapNode.js)
