> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FBXLoader.html.md) · [API online](https://threejs.org/docs/pages/FBXLoader.html)

*Inheritance: Loader →*

<a id="FBXLoader"></a>

# FBXLoader

A loader for the FBX format.

Requires FBX file to be >= 7.0 and in ASCII or >= 6400 in Binary format. Versions lower than this may load but will probably have errors.

Needs Support:

*   Morph normals / blend shape normals

FBX format references:

*   [C++ SDK reference](https://help.autodesk.com/view/FBX/2017/ENU/?guid=__cpp_ref_index_html)

Binary format specification:

*   [FBX binary file format specification](https://code.blender.org/2013/08/fbx-binary-file-format-specification/)

## Code Example

```js
const loader = new FBXLoader();
const object = await loader.loadAsync( 'models/fbx/stanford-bunny.fbx' );
scene.add( object );
```

<a id="Import"></a>

## Import

FBXLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FBXLoader } from 'three/addons/loaders/FBXLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new FBXLoader( manager : LoadingManager )

Constructs a new FBX loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="trimAnimationClips"></a>

### .trimAnimationClips : boolean

Whether to trim animation clips to the time range of their animation stacks and shift them to start at time zero. Useful for assets that define multiple clips on a single timeline.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded FBX asset to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="parse"></a>

### .parse( FBXBuffer : ArrayBuffer, path : string ) : Group

Parses the given FBX data and returns the resulting group.

**FBXBuffer**

The raw FBX data as an array buffer.

**path**

The URL base path.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** An object representing the parsed asset.

<a id="Source"></a>

## Source

[examples/jsm/loaders/FBXLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/FBXLoader.js)
