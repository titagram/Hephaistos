> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RectAreaLightUniformsLib.html.md) · [API online](https://threejs.org/docs/pages/RectAreaLightUniformsLib.html)

<a id="RectAreaLightUniformsLib"></a>

# RectAreaLightUniformsLib

This class is only relevant when using [RectAreaLight](RectAreaLight.md) with [WebGLRenderer](WebGLRenderer.md).

Before rect area lights can be used, the internal uniform library of the renderer must be enhanced with the following code.

## Code Example

```js
RectAreaLightUniformsLib.init();
```

<a id="Import"></a>

## Import

RectAreaLightUniformsLib is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RectAreaLightUniformsLib } from 'three/addons/lights/RectAreaLightUniformsLib.js';
```

## Static Methods

### .init()

Inits the uniform library required when using rect area lights.

<a id="Source"></a>

## Source

[examples/jsm/lights/RectAreaLightUniformsLib.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/RectAreaLightUniformsLib.js)
