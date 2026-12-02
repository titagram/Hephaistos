> Three.js r187 · Core / Scenes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FogExp2.html.md) · [API online](https://threejs.org/docs/pages/FogExp2.html)

<a id="FogExp2"></a>

# FogExp2

This class can be used to define an exponential squared fog, which gives a clear view near the camera and a faster than exponentially densening fog farther from the camera.

## Code Example

```js
const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2( 0xcccccc, 0.002 );
```

<a id="Constructor"></a>

## Constructor

### new FogExp2( color : number | Color, density : number )

Constructs a new fog.

**color**

The fog's color.

**density**

Defines how fast the fog will grow dense.

Default is `0.00025`.

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

The fog's color.

<a id="density"></a>

### .density : number

Defines how fast the fog will grow dense.

Default is `0.00025`.

<a id="isFogExp2"></a>

### .isFogExp2 : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the fog.

<a id="Methods"></a>

## Methods

<a id="clone"></a>

### .clone() : FogExp2

Returns a new fog with copied values from this instance.

**Returns:** A clone of this instance.

<a id="toJSON"></a>

### .toJSON( meta : Object | string ) : Object

Serializes the fog into JSON.

**meta**

An optional value holding meta information about the serialization.

**Returns:** A JSON object representing the serialized fog

<a id="Source"></a>

## Source

[src/scenes/FogExp2.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/scenes/FogExp2.js)
