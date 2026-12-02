> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Projector.html.md) · [API online](https://threejs.org/docs/pages/Projector.html)

<a id="Projector"></a>

# Projector

This class can project a given scene in 3D space into a 2D representation used for rendering with a 2D API. `Projector` is currently used by [SVGRenderer](SVGRenderer.md) and was previously used by the legacy `CanvasRenderer`.

<a id="Import"></a>

## Import

Projector is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Projector } from 'three/addons/renderers/Projector.js';
```

<a id="Constructor"></a>

## Constructor

### new Projector()

Constructs a new projector.

<a id="Methods"></a>

## Methods

<a id="projectScene"></a>

### .projectScene( scene : Object3D, camera : Camera, sortObjects : boolean, sortElements : boolean ) : Object

Projects the given scene in 3D space into a 2D representation. The result is an object with renderable items.

**scene**

A scene or any other type of 3D object.

**camera**

The camera.

**sortObjects**

Whether to sort objects or not.

**sortElements**

Whether to sort elements (faces, lines and sprites) or not.

**Returns:** The projected scene as renderable objects.

<a id="Source"></a>

## Source

[examples/jsm/renderers/Projector.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/Projector.js)
