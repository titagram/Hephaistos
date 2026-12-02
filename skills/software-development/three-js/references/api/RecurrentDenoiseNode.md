> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RecurrentDenoiseNode.html.md) · [API online](https://threejs.org/docs/pages/RecurrentDenoiseNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="RecurrentDenoiseNode"></a>

# RecurrentDenoiseNode

Post processing node for denoising temporally-accumulated screen-space effects such as SSGI (ambient occlusion / indirect diffuse) and SSR (specular reflections).

The denoising kernel is selected at construction time via `mode`: `'diffuse'` (SSGI) or `'specular'` (SSR). The kernel uses a fixed 8-sample Vogel disk.

<a id="Import"></a>

## Import

RecurrentDenoiseNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { recurrentDenoise } from 'three/addons/tsl/display/RecurrentDenoiseNode.js';
```

<a id="Constructor"></a>

## Constructor

### new RecurrentDenoiseNode( inputTexture : TextureNode, camera : Camera, options : RecurrentDenoiseNodeOptions )

**inputTexture**

Temporally filtered input to denoise (e.g. TRAA output).

**camera**

**options**

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="accumulate"></a>

### .accumulate : boolean

When `true`, apply temporal blending after spatial denoising. When `false`, output spatially filtered colour only (alpha is passed through from the input temporal pass).

<a id="alphaSource"></a>

### .alphaSource : DenoiseAlphaSource

Which channel of the raw texture drives alpha-based edge stopping. `'raylength'` — alpha encodes SSR ray length; `'ao'` — alpha encodes AO factor; `'none'` — skip alpha-based edge stopping.

Default is `'raylength'`.

<a id="mode"></a>

### .mode : DenoiseMode

Denoising kernel type.

<a id="Methods"></a>

## Methods

<a id="getRenderTarget"></a>

### .getRenderTarget() : RenderTarget

Returns the internal output render target (e.g. for temporal reprojection/SSGI temporal feedback loops).

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/RecurrentDenoiseNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/RecurrentDenoiseNode.js)
