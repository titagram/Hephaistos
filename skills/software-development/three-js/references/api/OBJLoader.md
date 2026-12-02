> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OBJLoader.html.md) · [API online](https://threejs.org/docs/pages/OBJLoader.html)

*Inheritance: Loader →*

<a id="OBJLoader"></a>

# OBJLoader

A loader for the OBJ format.

The [OBJ format](https://en.wikipedia.org/wiki/Wavefront_.obj_file) is a simple data-format that represents 3D geometry in a human readable format as the position of each vertex, the UV position of each texture coordinate vertex, vertex normals, and the faces that make each polygon defined as a list of vertices, and texture vertices.

## Code Example

```js
const loader = new OBJLoader();
const object = await loader.loadAsync( 'models/monster.obj' );
scene.add( object );
```

<a id="Import"></a>

## Import

OBJLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OBJLoader } from 'three/addons/loaders/OBJLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new OBJLoader( manager : LoadingManager )

Constructs a new OBJ loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="materials"></a>

### .materials : MaterialCreator

A reference to a material creator.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded OBJ asset to the `onLoad()` callback.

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

### .parse( text : string ) : Group

Parses the given OBJ data and returns the resulting group.

**text**

The raw OBJ data as a string.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed OBJ.

<a id="setMaterials"></a>

### .setMaterials( materials : MaterialCreator ) : OBJLoader

Sets the material creator for this OBJ. This object is loaded via [MTLLoader](MTLLoader.md).

**materials**

An object that creates the materials for this OBJ.

**Returns:** A reference to this loader.

<a id="Source"></a>

## Source

[examples/jsm/loaders/OBJLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/OBJLoader.js)
