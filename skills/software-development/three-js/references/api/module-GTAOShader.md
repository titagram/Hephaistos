> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-GTAOShader.html.md) · [API online](https://threejs.org/docs/pages/module-GTAOShader.html)

<a id="GTAOShader"></a>

# GTAOShader

<a id="Import"></a>

## Import

GTAOShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GTAOShader } from 'three/addons/shaders/GTAOShader.js';
```

<a id="Properties"></a>

## Properties

<a id="GTAOBlendShader"></a>

### .GTAOBlendShader : Object (inner, constant)

GTAO blend shader. Use by [GTAOPass](GTAOPass.md).

<a id="GTAODepthShader"></a>

### .GTAODepthShader : Object (inner, constant)

GTAO depth shader. Use by [GTAOPass](GTAOPass.md).

### .GTAOShader : ShaderMaterial~Shader (inner, constant)

GTAO shader. Use by [GTAOPass](GTAOPass.md).

References:

*   [Practical Realtime Strategies for Accurate Indirect Occlusion](https://iryoku.com/downloads/Practical-Realtime-Strategies-for-Accurate-Indirect-Occlusion.pdf).
*   [Horizon-Based Indirect Lighting (HBIL)](https://github.com/Patapom/GodComplex/blob/master/Tests/TestHBIL/2018%20Mayaux%20-%20Horizon-Based%20Indirect%20Lighting%20\(HBIL\).pdf)

<a id="Source"></a>

## Source

[examples/jsm/shaders/GTAOShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/GTAOShader.js)
