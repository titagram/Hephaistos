> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ImageBitmapLoader.html.md) · [API online](https://threejs.org/docs/pages/ImageBitmapLoader.html)

*Inheritance: Loader →*

<a id="ImageBitmapLoader"></a>

# ImageBitmapLoader

A loader for loading images as an [ImageBitmap](https://developer.mozilla.org/en-US/docs/Web/API/ImageBitmap). An `ImageBitmap` provides an asynchronous and resource efficient pathway to prepare textures for rendering.

Note that [Texture#flipY](Texture.md#flipY) and [Texture#premultiplyAlpha](Texture.md#premultiplyAlpha) are ignored with image bitmaps. These options need to be configured via [ImageBitmapLoader#setOptions](#setOptions) prior to loading, unlike regular images which can be configured on the Texture to set these options on GPU upload instead.

To match the default behaviour of [Texture](Texture.md), the following options are needed:

```js
{ imageOrientation: 'flipY', premultiplyAlpha: 'none' }
```

Also note that unlike [FileLoader](FileLoader.md), this loader will only avoid multiple concurrent requests to the same URL if [Cache](Cache.md) is enabled.

```js
const loader = new THREE.ImageBitmapLoader();
loader.setOptions( { imageOrientation: 'flipY' } ); // set options if needed
const imageBitmap = await loader.loadAsync( 'image.png' );
const texture = new THREE.Texture( imageBitmap );
texture.needsUpdate = true;
```

<a id="Constructor"></a>

## Constructor

### new ImageBitmapLoader( manager : LoadingManager )

Constructs a new image bitmap loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="isImageBitmapLoader"></a>

### .isImageBitmapLoader : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="options"></a>

### .options : Object

Represents the loader options.

Default is `{premultiplyAlpha:'none'}`.

<a id="Methods"></a>

## Methods

<a id="abort"></a>

### .abort() : ImageBitmapLoader

Aborts ongoing fetch requests.

**Overrides:** [Loader#abort](Loader.md#abort)

**Returns:** A reference to this instance.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded image bitmap to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Unsupported in this loader.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="setOptions"></a>

### .setOptions( options : Object ) : ImageBitmapLoader

Sets the given loader options. The structure of the object must match the `options` parameter of [createImageBitmap](https://developer.mozilla.org/en-US/docs/Web/API/Window/createImageBitmap).

Note: When caching is enabled, the cache key is based on the URL only. Loading the same URL with different options will return the cached result of the first request.

**options**

The loader options to set.

**Returns:** A reference to this image bitmap loader.

<a id="Source"></a>

## Source

[src/loaders/ImageBitmapLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/ImageBitmapLoader.js)
