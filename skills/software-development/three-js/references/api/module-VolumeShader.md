> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-VolumeShader.html.md) · [API online](https://threejs.org/docs/pages/module-VolumeShader.html)

<a id="VolumeShader"></a>

# VolumeShader

<a id="Import"></a>

## Import

VolumeShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { VolumeRenderShader1 } from 'three/addons/shaders/VolumeShader.js';
```

<a id="Properties"></a>

## Properties

<a id="VolumeRenderShader1"></a>

### .VolumeRenderShader1 : ShaderMaterial~Shader (inner, constant)

Shaders to render 3D volumes using raycasting. The applied techniques are based on similar implementations in the Visvis and Vispy projects. This is not the only approach, therefore it's marked 1.

<a id="Source"></a>

## Source

[examples/jsm/shaders/VolumeShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/VolumeShader.js)
