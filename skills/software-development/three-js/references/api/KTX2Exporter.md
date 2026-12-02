> Three.js r187 · Addons / Exporters · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/KTX2Exporter.html.md) · [API online](https://threejs.org/docs/pages/KTX2Exporter.html)

<a id="KTX2Exporter"></a>

# KTX2Exporter

An exporter for KTX2.

## Code Example

```js
const exporter = new KTX2Exporter();
const result = await exporter.parse( dataTexture );
```

<a id="Import"></a>

## Import

KTX2Exporter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { KTX2Exporter } from 'three/addons/exporters/KTX2Exporter.js';
```

<a id="Constructor"></a>

## Constructor

### new KTX2Exporter()

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( arg1 : DataTexture | Data3DTexture | WebGPURenderer | WebGLRenderer, arg2 : RenderTarget ) : Promise.<Uint8Array> (async)

This method has two variants.

*   When exporting a data texture, it receives one parameter. The data or 3D data texture.
*   When exporting a render target, it receives two parameters. The renderer and the render target.

**arg1**

The data texture to export or a renderer.

**arg2**

The render target that should be exported

**Returns:** A Promise that resolves with the exported KTX2.

<a id="Source"></a>

## Source

[examples/jsm/exporters/KTX2Exporter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/exporters/KTX2Exporter.js)
