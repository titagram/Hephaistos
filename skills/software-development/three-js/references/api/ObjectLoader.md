> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ObjectLoader.html.md) · [API online](https://threejs.org/docs/pages/ObjectLoader.html)

*Inheritance: Loader →*

<a id="ObjectLoader"></a>

# ObjectLoader

A loader for loading a JSON resource in the [JSON Object/Scene format](https://github.com/mrdoob/three.js/wiki/JSON-Object-Scene-format-4). The files are internally loaded via [FileLoader](FileLoader.md).

## Code Example

```js
const loader = new THREE.ObjectLoader();
const obj = await loader.loadAsync( 'models/json/example.json' );
scene.add( obj );
// Alternatively, to parse a previously loaded JSON structure
const object = await loader.parseAsync( a_json_object );
scene.add( object );
```

<a id="Constructor"></a>

## Constructor

### new ObjectLoader( manager : LoadingManager )

Constructs a new object loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded 3D object to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="loadAsync"></a>

### .loadAsync( url : string, onProgress : onProgressCallback ) : Promise.<Object3D> (async)

Async version of [ObjectLoader#load](#load).

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onProgress**

Executed while the loading is in progress.

**Overrides:** [Loader#loadAsync](Loader.md#loadAsync)

**Returns:** A Promise that resolves with the loaded 3D object.

<a id="parse"></a>

### .parse( json : Object, onLoad : onLoad ) : Object3D

Parses the given JSON. This is used internally by [ObjectLoader#load](#load) but can also be used directly to parse a previously loaded JSON structure.

**json**

The serialized 3D object.

**onLoad**

Executed when all resources (e.g. textures) have been fully loaded.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed 3D object.

<a id="parseAsync"></a>

### .parseAsync( json : Object ) : Promise.<Object3D> (async)

Async version of [ObjectLoader#parse](#parse).

**json**

The serialized 3D object.

**Returns:** A Promise that resolves with the parsed 3D object.

## Static Methods

<a id="registerGeometry"></a>

### .registerGeometry( type : string, geometryClass : BufferGeometry.constructor )

Registers the given geometry at the internal geometry library.

**type**

The geometry type.

**geometryClass**

The geometry class.

<a id="Source"></a>

## Source

[src/loaders/ObjectLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/ObjectLoader.js)
