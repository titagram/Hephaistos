> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationLoader.html.md) · [API online](https://threejs.org/docs/pages/AnimationLoader.html)

*Inheritance: Loader →*

<a id="AnimationLoader"></a>

# AnimationLoader

Class for loading animation clips in the JSON format. The files are internally loaded via [FileLoader](FileLoader.md).

## Code Example

```js
const loader = new THREE.AnimationLoader();
const animations = await loader.loadAsync( 'animations/animation.js' );
```

<a id="Constructor"></a>

## Constructor

### new AnimationLoader( manager : LoadingManager )

Constructs a new animation loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded animations as an array holding instances of [AnimationClip](AnimationClip.md) to the `onLoad()` callback.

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

### .parse( json : Object ) : Array.<AnimationClip>

Parses the given JSON object and returns an array of animation clips.

**json**

The serialized animation clips.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed animation clips.

<a id="Source"></a>

## Source

[src/loaders/AnimationLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/AnimationLoader.js)
