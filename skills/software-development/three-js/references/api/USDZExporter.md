> Three.js r187 · Addons / Exporters · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/USDZExporter.html.md) · [API online](https://threejs.org/docs/pages/USDZExporter.html)

<a id="USDZExporter"></a>

# USDZExporter

An exporter for USDZ.

## Code Example

```js
const exporter = new USDZExporter();
const arraybuffer = await exporter.parseAsync( scene );
```

<a id="Import"></a>

## Import

USDZExporter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { USDZExporter } from 'three/addons/exporters/USDZExporter.js';
```

<a id="Constructor"></a>

## Constructor

### new USDZExporter()

Constructs a new USDZ exporter.

<a id="Properties"></a>

## Properties

<a id="textureUtils"></a>

### .textureUtils : WebGLTextureUtils | WebGPUTextureUtils

A reference to a texture utils module.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( scene : Object3D, onDone : USDZExporter~OnDone, onError : USDZExporter~OnError, options : USDZExporter~Options )

Parse the given 3D object and generates the USDZ output.

**scene**

The 3D object to export.

**onDone**

A callback function that is executed when the export has finished.

**onError**

A callback function that is executed when an error happens.

**options**

The export options.

<a id="parseAsync"></a>

### .parseAsync( scene : Object3D, options : USDZExporter~Options ) : Promise.<ArrayBuffer> (async)

Async version of [USDZExporter#parse](#parse).

**scene**

The 3D object to export.

**options**

The export options.

**Returns:** A Promise that resolved with the exported USDZ data.

<a id="setTextureUtils"></a>

### .setTextureUtils( utils : WebGLTextureUtils | WebGPUTextureUtils )

Sets the texture utils for this exporter. Only relevant when compressed textures have to be exported.

Depending on whether you use [WebGLRenderer](WebGLRenderer.md) or [WebGPURenderer](WebGPURenderer.md), you must inject the corresponding texture utils [module:WebGLTextureUtils](module-WebGLTextureUtils.md) or [module:WebGPUTextureUtils](module-WebGPUTextureUtils.md).

**utils**

The texture utils.

## Type Definitions

<a id="OnDone"></a>

### .OnDone( result : ArrayBuffer )

onDone callback of `USDZExporter`.

**result**

The generated USDZ.

<a id="OnError"></a>

### .OnError( error : Error )

onError callback of `USDZExporter`.

**error**

The error object.

<a id="Options"></a>

### .Options

Export options of `USDZExporter`.

**maxTextureSize**  
number

The maximum texture size that is going to be exported.

Default is `1024`.

**includeAnchoringProperties**  
boolean

Whether to include anchoring properties or not.

Default is `true`.

**onlyVisible**  
boolean

Export only visible 3D objects.

Default is `true`.

**ar**  
Object

If `includeAnchoringProperties` is set to `true`, the anchoring type and alignment can be configured via `ar.anchoring.type` and `ar.planeAnchoring.alignment`.

**quickLookCompatible**  
boolean

Whether to make the exported USDZ compatible to QuickLook which means the asset is modified to accommodate the bugs FB10036297 and FB11442287 (Apple Feedback).

Default is `false`.

**animations**  
Array.<[AnimationClip](AnimationClip.md)\>

Animation clips to bake into `xformOp` time samples on the targeted objects. Only `position`, `quaternion`, and `scale` tracks are exported.

Default is `[]`.

**animationFrameRate**  
number

Time codes per second used when writing animation samples.

Default is `60`.

<a id="Source"></a>

## Source

[examples/jsm/exporters/USDZExporter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/exporters/USDZExporter.js)
