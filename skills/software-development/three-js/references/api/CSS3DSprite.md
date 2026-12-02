> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSS3DSprite.html.md) · [API online](https://threejs.org/docs/pages/CSS3DSprite.html)

*Inheritance: EventDispatcher → Object3D → CSS3DObject →*

<a id="CSS3DSprite"></a>

# CSS3DSprite

A specialized version of [CSS3DObject](CSS3DObject.md) that represents DOM elements as sprites.

<a id="Import"></a>

## Import

CSS3DSprite is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSS3DSprite } from 'three/addons/renderers/CSS3DRenderer.js';
```

<a id="Constructor"></a>

## Constructor

### new CSS3DSprite( element : HTMLElement )

Constructs a new CSS3D sprite object.

**element**

The DOM element.

<a id="Properties"></a>

## Properties

<a id="isCSS3DSprite"></a>

### .isCSS3DSprite : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="rotation2D"></a>

### .rotation2D : number

The sprite's rotation in radians.

Default is `0`.

<a id="Source"></a>

## Source

[examples/jsm/renderers/CSS3DRenderer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/CSS3DRenderer.js)
