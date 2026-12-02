> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BufferGeometryLoader.html.md) · [API online](https://threejs.org/docs/pages/BufferGeometryLoader.html)

*Inheritance: Loader →*

<a id="BufferGeometryLoader"></a>

# BufferGeometryLoader

Class for loading geometries. The files are internally loaded via [FileLoader](FileLoader.md).

## Code Example

```js
const loader = new THREE.BufferGeometryLoader();
const geometry = await loader.loadAsync( 'models/json/pressure.json' );
const material = new THREE.MeshBasicMaterial( { color: 0xF5F5F5 } );
const object = new THREE.Mesh( geometry, material );
scene.add( object );
```

<a id="Constructor"></a>

## Constructor

### new BufferGeometryLoader( manager : LoadingManager )

Constructs a new geometry loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded geometry to the `onLoad()` callback.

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

### .parse( json : Object ) : BufferGeometry

Parses the given JSON object and returns a geometry.

**json**

The serialized geometry.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed geometry.

<a id="Source"></a>

## Source

[src/loaders/BufferGeometryLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/BufferGeometryLoader.js)
