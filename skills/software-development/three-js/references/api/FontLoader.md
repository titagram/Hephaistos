> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FontLoader.html.md) · [API online](https://threejs.org/docs/pages/FontLoader.html)

*Inheritance: Loader →*

<a id="FontLoader"></a>

# FontLoader

A loader for loading fonts.

You can convert fonts online using [facetype.js](https://gero3.github.io/facetype.js/).

## Code Example

```js
const loader = new FontLoader();
const font = await loader.loadAsync( 'fonts/helvetiker_regular.typeface.json' );
```

<a id="Import"></a>

## Import

FontLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FontLoader } from 'three/addons/loaders/FontLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new FontLoader( manager : LoadingManager )

Constructs a new font loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded font to the `onLoad()` callback.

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

### .parse( json : Object ) : Font

Parses the given font data and returns the resulting font.

**json**

The raw font data as a JSON object.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The font.

<a id="Source"></a>

## Source

[examples/jsm/loaders/FontLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/FontLoader.js)
