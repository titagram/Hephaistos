> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TextureSource.html.md) · [API online](https://threejs.org/docs/pages/TextureSource.html)

<a id="TextureSource"></a>

# TextureSource

Represents the data source of a texture.

The main purpose of this class is to decouple the data definition from the texture definition so the same data can be used with multiple texture instances.

<a id="Constructor"></a>

## Constructor

### new TextureSource( data : any )

Constructs a new texture source.

**data**

The data definition of a texture.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="data"></a>

### .data : any

The data definition of a texture.

<a id="dataReady"></a>

### .dataReady : boolean

This property is only relevant when [TextureSource#needsUpdate](#needsUpdate) is set to `true` and provides more control on how texture data should be processed. When `dataReady` is set to `false`, the engine performs the memory allocation (if necessary) but does not transfer the data into the GPU memory.

Default is `true`.

<a id="id"></a>

### .id : number (readonly)

The ID of the source.

<a id="isTextureSource"></a>

### .isTextureSource : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="needsUpdate"></a>

### .needsUpdate : boolean

When the property is set to `true`, the engine allocates the memory for the texture (if necessary) and triggers the actual texture upload to the GPU next time the source is used.

Default is `false`.

<a id="uuid"></a>

### .uuid : string (readonly)

The UUID of the source.

<a id="version"></a>

### .version : number (readonly)

This starts at `0` and counts how many times [TextureSource#needsUpdate](#needsUpdate) is set to `true`.

Default is `0`.

<a id="Methods"></a>

## Methods

<a id="getSize"></a>

### .getSize( target : Vector2 | Vector3 ) : Vector2 | Vector3

Returns the dimensions of the source into the given target vector.

**target**

The target object the result is written into.

**Returns:** The dimensions of the source.

<a id="toJSON"></a>

### .toJSON( meta : Object | string ) : Object

Serializes the source into JSON.

**meta**

An optional value holding meta information about the serialization.

See:

*   [ObjectLoader#parse](ObjectLoader.md#parse)

**Returns:** A JSON object representing the serialized source.

<a id="Source"></a>

## Source

[src/textures/TextureSource.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/TextureSource.js)
