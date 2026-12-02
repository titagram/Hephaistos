> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BVHLoader.html.md) · [API online](https://threejs.org/docs/pages/BVHLoader.html)

*Inheritance: Loader →*

<a id="BVHLoader"></a>

# BVHLoader

A loader for the BVH format.

Imports BVH files and outputs a single [Skeleton](Skeleton.md) and [AnimationClip](AnimationClip.md). The loader only supports BVH files containing a single root right now.

## Code Example

```js
const loader = new BVHLoader();
const result = await loader.loadAsync( 'models/bvh/pirouette.bvh' );
// visualize skeleton
const skeletonHelper = new THREE.SkeletonHelper( result.skeleton.bones[ 0 ] );
scene.add( result.skeleton.bones[ 0 ] );
scene.add( skeletonHelper );
// play animation clip
mixer = new THREE.AnimationMixer( result.skeleton.bones[ 0 ] );
mixer.clipAction( result.clip ).play();
```

<a id="Import"></a>

## Import

BVHLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { BVHLoader } from 'three/addons/loaders/BVHLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new BVHLoader( manager : LoadingManager )

Constructs a new BVH loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="animateBonePositions"></a>

### .animateBonePositions : boolean

Whether to animate bone positions or not.

Default is `true`.

<a id="animateBoneRotations"></a>

### .animateBoneRotations : boolean

Whether to animate bone rotations or not.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded BVH asset to the `onLoad()` callback.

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

### .parse( text : string ) : Object

Parses the given BVH data and returns the resulting data.

**text**

The raw BVH data as a string.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** An object representing the parsed asset.

<a id="Source"></a>

## Source

[examples/jsm/loaders/BVHLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/BVHLoader.js)
