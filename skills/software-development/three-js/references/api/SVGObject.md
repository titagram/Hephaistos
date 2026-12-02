> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SVGObject.html.md) · [API online](https://threejs.org/docs/pages/SVGObject.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="SVGObject"></a>

# SVGObject

Can be used to wrap SVG elements into a 3D object.

<a id="Import"></a>

## Import

SVGObject is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SVGObject } from 'three/addons/renderers/SVGRenderer.js';
```

<a id="Constructor"></a>

## Constructor

### new SVGObject( node : SVGElement )

Constructs a new SVG object.

**node**

The SVG element.

<a id="Properties"></a>

## Properties

<a id="isSVGObject"></a>

### .isSVGObject : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="node"></a>

### .node : SVGElement

This SVG element.

<a id="Source"></a>

## Source

[examples/jsm/renderers/SVGRenderer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/SVGRenderer.js)
