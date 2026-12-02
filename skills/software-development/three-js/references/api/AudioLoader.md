> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AudioLoader.html.md) · [API online](https://threejs.org/docs/pages/AudioLoader.html)

*Inheritance: Loader →*

<a id="AudioLoader"></a>

# AudioLoader

Class for loading audio buffers. Audios are internally loaded via [FileLoader](FileLoader.md).

## Code Example

```js
const audioListener = new THREE.AudioListener();
const ambientSound = new THREE.Audio( audioListener );
const loader = new THREE.AudioLoader();
const audioBuffer = await loader.loadAsync( 'audio/ambient_ocean.ogg' );
ambientSound.setBuffer( audioBuffer );
ambientSound.play();
```

<a id="Constructor"></a>

## Constructor

### new AudioLoader( manager : LoadingManager )

Constructs a new audio loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded audio buffer to the `onLoad()` callback.

**url**

The path/URL of the file to be loaded. This can also be a data URI.

**onLoad**

Executed when the loading process has been finished.

**onProgress**

Executed while the loading is in progress.

**onError**

Executed when errors occur.

**Overrides:** [Loader#load](Loader.md#load)

<a id="Source"></a>

## Source

[src/loaders/AudioLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/AudioLoader.js)
