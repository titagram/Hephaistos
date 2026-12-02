> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BumpMapNode.html.md) · [API online](https://threejs.org/docs/pages/BumpMapNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="BumpMapNode"></a>

# BumpMapNode

This class can be used for applying bump maps to materials.

## Code Example

```js
material.normalNode = bumpMap( texture( bumpTex ) );
```

<a id="Constructor"></a>

## Constructor

### new BumpMapNode( textureNode : Node.<float>, scaleNode : Node.<float>, normalNode : Node.<vec3> )

Constructs a new bump map node.

**textureNode**

Represents the bump map data.

**scaleNode**

Controls the intensity of the bump effect.

Default is `null`.

**normalNode**

The view-space normal to perturb.

Default is `normalView`.

<a id="Properties"></a>

## Properties

<a id="normalNode"></a>

### .normalNode : Node.<vec3>

The view-space normal to perturb.

Default is `normalView`.

<a id="scaleNode"></a>

### .scaleNode : Node.<float>

Controls the intensity of the bump effect.

Default is `null`.

<a id="textureNode"></a>

### .textureNode : Node.<float>

Represents the bump map data.

<a id="Source"></a>

## Source

[src/nodes/display/BumpMapNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/display/BumpMapNode.js)
