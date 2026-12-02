> Three.js r187 · Addons / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PDBLoader.html.md) · [API online](https://threejs.org/docs/pages/PDBLoader.html)

*Inheritance: Loader →*

<a id="PDBLoader"></a>

# PDBLoader

A loader for the PDB format.

The [Protein Data Bank](https://en.wikipedia.org/wiki/Protein_Data_Bank_\(file_format\)) file format is a textual file describing the three-dimensional structures of molecules.

## Code Example

```js
const loader = new PDBLoader();
const pdb = await loader.loadAsync( 'models/pdb/ethanol.pdb' );
const geometryAtoms = pdb.geometryAtoms;
const geometryBonds = pdb.geometryBonds;
const json = pdb.json;
```

<a id="Import"></a>

## Import

PDBLoader is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { PDBLoader } from 'three/addons/loaders/PDBLoader.js';
```

<a id="Constructor"></a>

## Constructor

### new PDBLoader( manager : LoadingManager )

Constructs a new PDB loader.

**manager**

The loading manager.

<a id="Methods"></a>

## Methods

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and passes the loaded PDB asset to the `onLoad()` callback.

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

### .parse( text : string ) : Object

Parses the given PDB data and returns an object holding the atoms and bond geometries as well as the raw atom data as JSON.

**text**

The raw PDB data as a string.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The result object.

<a id="Source"></a>

## Source

[examples/jsm/loaders/PDBLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/loaders/PDBLoader.js)
