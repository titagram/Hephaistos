> Three.js r187 · Core / Loaders · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaterialLoader.html.md) · [API online](https://threejs.org/docs/pages/MaterialLoader.html)

*Inheritance: Loader →*

<a id="MaterialLoader"></a>

# MaterialLoader

Class for loading materials. The files are internally loaded via [FileLoader](FileLoader.md).

This loader does not support node materials. Use [NodeMaterialLoader](NodeMaterialLoader.md) instead.

## Code Example

```js
const loader = new THREE.MaterialLoader();
const material = await loader.loadAsync( 'material.json' );
```

<a id="Constructor"></a>

## Constructor

### new MaterialLoader( manager : LoadingManager )

Constructs a new material loader.

**manager**

The loading manager.

<a id="Properties"></a>

## Properties

<a id="textures"></a>

### .textures : Object.<string, Texture>

A dictionary holding textures used by the material.

<a id="Methods"></a>

## Methods

<a id="createMaterialFromType"></a>

### .createMaterialFromType( type : string ) : Material

Creates a material for the given type.

**type**

The material type.

**Returns:** The new material.

<a id="load"></a>

### .load( url : string, onLoad : function, onProgress : onProgressCallback, onError : onErrorCallback )

Starts loading from the given URL and pass the loaded material to the `onLoad()` callback.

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

### .parse( json : Object ) : Material

Parses the given JSON object and returns a material.

**json**

The serialized material.

**Overrides:** [Loader#parse](Loader.md#parse)

**Returns:** The parsed material.

<a id="setTextures"></a>

### .setTextures( value : Object ) : MaterialLoader

Textures are not embedded in the material JSON so they have to be injected before the loading process starts.

**value**

A dictionary holding textures for material properties.

**Returns:** A reference to this material loader.

## Static Methods

### .createMaterialFromType( type : string ) : Material

Creates a material for the given type.

**type**

The material type.

**Returns:** The new material.

<a id="registerMaterial"></a>

### .registerMaterial( type : string, materialClass : Material.constructor )

Registers the given material at the internal material library.

**type**

The material type.

**materialClass**

The material class.

<a id="Source"></a>

## Source

[src/loaders/MaterialLoader.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/loaders/MaterialLoader.js)
