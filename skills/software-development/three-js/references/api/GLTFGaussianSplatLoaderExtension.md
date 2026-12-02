> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GLTFGaussianSplatLoaderExtension.html.md) · [API online](https://threejs.org/docs/pages/GLTFGaussianSplatLoaderExtension.html)

<a id="GLTFGaussianSplatLoaderExtension"></a>

# GLTFGaussianSplatLoaderExtension

A glTF loader plugin for `KHR_gaussian_splatting`.

This plugin must be registered explicitly because [GaussianSplat](GaussianSplat.md) requires [WebGPURenderer](WebGPURenderer.md).

## Code Example

```js
const loader = new GLTFLoader();
loader.register( function ( parser ) {
	return new GLTFGaussianSplatLoaderExtension( parser );
} );
```

<a id="Import"></a>

## Import

GLTFGaussianSplatLoaderExtension is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GLTFGaussianSplatLoaderExtension } from 'three/addons/loaders/GLTFGaussianSplatLoaderExtension.js';
```

<a id="Constructor"></a>

## Constructor

### new GLTFGaussianSplatLoaderExtension( parser : GLTFParser )

Constructs a new glTF gaussian splatting extension plugin.

**parser**

The glTF parser.

<a id="Methods"></a>

## Methods

<a id="loadMesh"></a>

### .loadMesh( meshIndex : number ) : Promise.<(Group|GaussianSplat)>

Loads a glTF mesh containing gaussian splat primitives.

**meshIndex**

The mesh index.

**Returns:** The loaded mesh or `null` when the mesh does not use this extension.

<a id="Source"></a>

## Source

[examples/jsm/loaders/GLTFGaussianSplatLoaderExtension.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/GLTFGaussianSplatLoaderExtension.js)
