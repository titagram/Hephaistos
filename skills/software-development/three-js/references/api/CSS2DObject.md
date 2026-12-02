> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CSS2DObject.html.md) · [API online](https://threejs.org/docs/pages/CSS2DObject.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="CSS2DObject"></a>

# CSS2DObject

The only type of 3D object that is supported by [CSS2DRenderer](CSS2DRenderer.md).

<a id="Import"></a>

## Import

CSS2DObject is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { CSS2DObject } from 'three/addons/renderers/CSS2DRenderer.js';
```

<a id="Constructor"></a>

## Constructor

### new CSS2DObject( element : HTMLElement )

Constructs a new CSS2D object.

**element**

The DOM element.

<a id="Properties"></a>

## Properties

<a id="center"></a>

### .center : Vector2

The object's anchor point, and the point around which the object rotates. A value of `(0.5, 0.5)` corresponds to the midpoint of the object. A value of `(0, 0)` corresponds to the upper left corner of the object.

Default is `(0.5,0.5)`.

<a id="element"></a>

### .element : HTMLElement (readonly)

The DOM element which defines the appearance of this 3D object.

Default is `true`.

<a id="isCSS2DObject"></a>

### .isCSS2DObject : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="rotation2D"></a>

### .rotation2D : number

The object's angle of rotation, counterclockwise, in radians.

Default is `0`.

<a id="Source"></a>

## Source

[examples/jsm/renderers/CSS2DRenderer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/CSS2DRenderer.js)
