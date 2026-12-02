> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FileLoader.html.md) · [API online](https://threejs.org/docs/pages/FileLoader.html)

*Inheritance: Loader →*

<a id="FileLoader"></a>

# FileLoader

A low level class for loading resources with the Fetch API, used internally by most loaders. It can also be used directly to load any file type that does not have a loader.

This loader supports caching. If you want to use it, add `THREE.Cache.enabled = true;` once to your application.

## Code Example

```js
const loader = new THREE.FileLoader();
const data = await loader.loadAsync( 'example.txt' );
```

<a id="Constructor"></a>

## Constructor

### new FileLoader( manager : LoadingManager )

Constructs a new file loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="mimeType"></a>

### .mimeType : string

The expected mime type. Valid values can be found [here](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser/parseFromString#mimetype)

<a id="responseType"></a>

### .responseType : 'arraybuffer' | 'blob' | 'document' | 'json' | ''

The expected response type.

Default is `''`.

<a id="Methods"></a>

## Methods

<a id="abort"></a>

### .abort() : FileLoader

Aborts ongoing fetch requests.

**Overrides:** [Loader#abort](Loader.md#abort)

**Returns:** A reference to this instance.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded response to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="setMimeType"></a>

### .setMimeType( value : string ) : FileLoader

Sets the expected mime type of the loaded file.

**value**

The mime type.

**Returns:** A reference to this file loader.

<a id="setResponseType"></a>

### .setResponseType( value : 'arraybuffer' | 'blob' | 'document' | 'json' | '' ) : FileLoader

Sets the expected response type.

**value**

The response type.

**Returns:** A reference to this file loader.

<a id="Source"></a>

## Source

[src/loaders/FileLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/FileLoader.js)
