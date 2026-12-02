> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSS3DObject.html.md) · [API online](https://threejs.org/docs/pages/CSS3DObject.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="CSS3DObject"></a>

# CSS3DObject

The base 3D object that is supported by [CSS3DRenderer](CSS3DRenderer.md).

<a id="Import"></a>

## Import

CSS3DObject is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSS3DObject } from 'three/addons/renderers/CSS3DRenderer.js';
```

<a id="Constructor"></a>

## Constructor

### new CSS3DObject( element : HTMLElement )

Constructs a new CSS3D object.

**element**

The DOM element.

<a id="Properties"></a>

## Properties

<a id="element"></a>

### .element : HTMLElement (readonly)

The DOM element which defines the appearance of this 3D object.

Default is `true`.

<a id="isCSS3DObject"></a>

### .isCSS3DObject : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[examples/jsm/renderers/CSS3DRenderer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/CSS3DRenderer.js)
