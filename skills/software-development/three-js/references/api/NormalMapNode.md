> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NormalMapNode.html.md) · [API online](https://threejs.org/docs/pages/NormalMapNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="NormalMapNode"></a>

# NormalMapNode

This class can be used for applying normals maps to materials.

## Code Example

```js
material.normalNode = normalMap( texture( normalTex ) );
```

<a id="Constructor"></a>

## Constructor

### new NormalMapNode( node : Node.<vec3>, scaleNode : Node.<vec2> )

Constructs a new normal map node.

**node**

Represents the normal map data.

**scaleNode**

Controls the intensity of the effect.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="node"></a>

### .node : Node.<vec3>

Represents the normal map data.

<a id="normalMapType"></a>

### .normalMapType : TangentSpaceNormalMap | ObjectSpaceNormalMap

The normal map type.

Default is `TangentSpaceNormalMap`.

<a id="scaleNode"></a>

### .scaleNode : Node.<vec2>

Controls the intensity of the effect.

Default is `null`.

<a id="unpackNormalMode"></a>

### .unpackNormalMode : string

Controls how to unpack the sampled normal map values.

Default is `NoNormalPacking`.

<a id="Source"></a>

## Source

[src/nodes/display/NormalMapNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/NormalMapNode.js)
