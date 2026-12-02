> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GCodeLoader.html.md) · [API online](https://threejs.org/docs/pages/GCodeLoader.html)

*Inheritance: Loader →*

<a id="GCodeLoader"></a>

# GCodeLoader

A loader for the GCode format.

GCode files are usually used for 3D printing or CNC applications.

## Code Example

```js
const loader = new GCodeLoader();
const object = await loader.loadAsync( 'models/gcode/benchy.gcode' );
scene.add( object );
```

<a id="Import"></a>

## Import

GCodeLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { GCodeLoader } from 'three/addons/loaders/GCodeLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new GCodeLoader( manager : LoadingManager )

Constructs a new GCode loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="splitLayer"></a>

### .splitLayer : boolean

Whether to split layers or not.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded GCode asset to the `onLoad()` callback.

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

### .parse( data : string ) : Group

Parses the given GCode data and returns a group with lines.

**data**

The raw Gcode data as a string.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed GCode asset.

<a id="Source"></a>

## Source

[examples/jsm/loaders/GCodeLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/GCodeLoader.js)
