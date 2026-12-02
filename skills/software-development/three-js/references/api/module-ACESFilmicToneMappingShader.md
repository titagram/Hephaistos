> Three.js r187 · Addons / Shaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-ACESFilmicToneMappingShader.html.md) · [API online](https://threejs.org/docs/pages/module-ACESFilmicToneMappingShader.html)

<a id="ACESFilmicToneMappingShader"></a>

# ACESFilmicToneMappingShader

<a id="Import"></a>

## Import

ACESFilmicToneMappingShader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ACESFilmicToneMappingShader } from 'three/addons/shaders/ACESFilmicToneMappingShader.js';
```

<a id="Properties"></a>

## Properties

### .ACESFilmicToneMappingShader : ShaderMaterial~Shader (inner, constant)

ACES Filmic Tone Mapping Shader by Stephen Hill. Reference: [ltc\_blit.fs](https://github.com/selfshadow/ltc_code/blob/master/webgl/shaders/ltc/ltc_blit.fs)

This implementation of ACES is modified to accommodate a brighter viewing environment. The scale factor of 1/0.6 is subjective. See discussion in #19621.

<a id="Source"></a>

## Source

[examples/jsm/shaders/ACESFilmicToneMappingShader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/shaders/ACESFilmicToneMappingShader.js)
