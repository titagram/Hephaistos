> Three.js r187 · Addons / Exporters · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GLTFExporter.html.md) · [API online](https://threejs.org/docs/pages/GLTFExporter.html)

<a id="GLTFExporter"></a>

# GLTFExporter

An exporter for `glTF` 2.0.

glTF (GL Transmission Format) is an [open format specification](https://github.com/KhronosGroup/glTF/tree/master/specification/2.0) for efficient delivery and loading of 3D content. Assets may be provided either in JSON (.gltf) or binary (.glb) format. External files store textures (.jpg, .png) and additional binary data (.bin). A glTF asset may deliver one or more scenes, including meshes, materials, textures, skins, skeletons, morph targets, animations, lights, and/or cameras.

GLTFExporter supports the [glTF 2.0 extensions](https://github.com/KhronosGroup/glTF/tree/master/extensions/):

*   KHR\_lights\_punctual
*   KHR\_materials\_clearcoat
*   KHR\_materials\_dispersion
*   KHR\_materials\_emissive\_strength
*   KHR\_materials\_ior
*   KHR\_materials\_iridescence
*   KHR\_materials\_specular
*   KHR\_materials\_sheen
*   KHR\_materials\_transmission
*   KHR\_materials\_unlit
*   KHR\_materials\_volume
*   KHR\_mesh\_quantization
*   KHR\_texture\_transform
*   EXT\_materials\_bump
*   EXT\_mesh\_gpu\_instancing
*   EXT\_texture\_webp

The following glTF 2.0 extension is supported by an external user plugin:

*   [KHR\_materials\_variants](https://github.com/takahirox/three-gltf-extensions)

## Code Example

```js
const exporter = new GLTFExporter();
const data = await exporter.parseAsync( scene, options );
```

<a id="Import"></a>

## Import

GLTFExporter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GLTFExporter } from 'three/addons/exporters/GLTFExporter.js';
```

<a id="Constructor"></a>

## Constructor

### new GLTFExporter()

Constructs a new glTF exporter.

<a id="Properties"></a>

## Properties

<a id="textureUtils"></a>

### .textureUtils : WebGLTextureUtils | WebGPUTextureUtils

A reference to a texture utils module.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( input : Scene | Array.<Scene>, onDone : GLTFExporter~OnDone, onError : GLTFExporter~OnError, options : GLTFExporter~Options )

Parses the given scenes and generates the glTF output.

**input**

A scene or an array of scenes.

**onDone**

A callback function that is executed when the export has finished.

**onError**

A callback function that is executed when an error happens.

**options**

options

<a id="parseAsync"></a>

### .parseAsync( input : Scene | Array.<Scene>, options : GLTFExporter~Options ) : Promise.<(ArrayBuffer|string)>

Async version of [GLTFExporter#parse](#parse).

**input**

A scene or an array of scenes.

**options**

options.

**Returns:** A Promise that resolved with the exported glTF data.

<a id="register"></a>

### .register( callback : function ) : GLTFExporter

Registers a plugin callback. This API is internally used to implement the various glTF extensions but can also used by third-party code to add additional logic to the exporter.

**callback**

The callback function to register.

**Returns:** A reference to this exporter.

<a id="setTextureUtils"></a>

### .setTextureUtils( utils : WebGLTextureUtils | WebGPUTextureUtils ) : GLTFExporter

Sets the texture utils for this exporter. Only relevant when compressed textures have to be exported.

Depending on whether you use [WebGLRenderer](WebGLRenderer.md) or [WebGPURenderer](WebGPURenderer.md), you must inject the corresponding texture utils [module:WebGLTextureUtils](module-WebGLTextureUtils.md) or [module:WebGPUTextureUtils](module-WebGPUTextureUtils.md).

**utils**

The texture utils.

**Returns:** A reference to this exporter.

<a id="unregister"></a>

### .unregister( callback : function ) : GLTFExporter

Unregisters a plugin callback.

**callback**

The callback function to unregister.

**Returns:** A reference to this exporter.

## Type Definitions

<a id="OnDone"></a>

### .OnDone( result : ArrayBuffer | string )

onDone callback of `GLTFExporter`.

**result**

The generated .gltf (JSON) or .glb (binary).

<a id="OnError"></a>

### .OnError( error : Error )

onError callback of `GLTFExporter`.

**error**

The error object.

<a id="Options"></a>

### .Options

Export options of `GLTFExporter`.

**trs**  
boolean

Export position, rotation and scale instead of matrix per node.

Default is `false`.

**onlyVisible**  
boolean

Export only visible 3D objects.

Default is `true`.

**binary**  
boolean

Export in binary (.glb) format, returning an ArrayBuffer.

Default is `false`.

**maxTextureSize**  
number

Restricts the image maximum size (both width and height) to the given value.

Default is `Infinity`.

**animations**  
Array.<[AnimationClip](AnimationClip.md)\> | Array.<Array.<[AnimationClip](AnimationClip.md)\>>

List of animations to be included in the export. When exporting a single 3D object or scene, this is a flat list of clips. When exporting an array of multiple scenes, this must be a nested array with one list of clips per scene, matched to the input by index.

Default is `[]`.

**includeCustomExtensions**  
boolean

Export custom glTF extensions defined on an object's `userData.gltfExtensions` property.

Default is `false`.

**copyright**  
string

Export with a copyright notice embedded in the glTF.

Default is `null`.

<a id="Source"></a>

## Source

[examples/jsm/exporters/GLTFExporter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/exporters/GLTFExporter.js)
