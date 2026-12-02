> Three.js r187 · Core / Textures · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CubeTexture.html.md) · [API online](https://threejs.org/docs/pages/CubeTexture.html)

*Inheritance: EventDispatcher → Texture →*

<a id="CubeTexture"></a>

# CubeTexture

Creates a cube texture made up of six images.

## Code Example

```js
const loader = new THREE.CubeTextureLoader();
loader.setPath( 'textures/cube/pisa/' );
const textureCube = loader.load( [
	'px.png', 'nx.png', 'py.png', 'ny.png', 'pz.png', 'nz.png'
] );
const material = new THREE.MeshBasicMaterial( { color: 0xffffff, envMap: textureCube } );
```

<a id="Constructor"></a>

## Constructor

### new CubeTexture( images : Array.<Image>, mapping : number, wrapS : number, wrapT : number, magFilter : number, minFilter : number, format : number, type : number, anisotropy : number, colorSpace : string )

Constructs a new cube texture.

**images**

An array holding a image for each side of a cube.

Default is `[]`.

**mapping**

The texture mapping.

Default is `CubeReflectionMapping`.

**wrapS**

The wrapS value.

Default is `ClampToEdgeWrapping`.

**wrapT**

The wrapT value.

Default is `ClampToEdgeWrapping`.

**magFilter**

The mag filter value.

Default is `LinearFilter`.

**minFilter**

The min filter value.

Default is `LinearMipmapLinearFilter`.

**format**

The texture format.

Default is `RGBAFormat`.

**type**

The texture type.

Default is `UnsignedByteType`.

**anisotropy**

The anisotropy value.

Default is `Texture.DEFAULT_ANISOTROPY`.

**colorSpace**

The color space value.

Default is `NoColorSpace`.

<a id="Properties"></a>

## Properties

<a id="flipY"></a>

### .flipY : boolean

If set to `true`, the texture is flipped along the vertical axis when uploaded to the GPU.

Overwritten and set to `false` by default.

Default is `false`.

**Overrides:** [Texture#flipY](Texture.md#flipY)

<a id="images"></a>

### .images : Array.<Image>

Alias for [CubeTexture#image](https://threejs.org/docs/pages/CubeTexture.html#image).

<a id="isCubeTexture"></a>

### .isCubeTexture : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/textures/CubeTexture.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/textures/CubeTexture.js)
