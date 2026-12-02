> Three.js r187 · Core / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RectAreaLight.html.md) · [API online](https://threejs.org/docs/pages/RectAreaLight.html)

*Inheritance: EventDispatcher → Object3D → Light →*

<a id="RectAreaLight"></a>

# RectAreaLight

This class emits light uniformly across the face a rectangular plane. This light type can be used to simulate light sources such as bright windows or strip lighting.

Important Notes:

*   There is no shadow support.
*   Only PBR materials are supported.
*   You have to include `RectAreaLightUniformsLib` (`WebGLRenderer`) or `RectAreaLightTexturesLib` (`WebGPURenderer`) into your app and init the uniforms/textures.

## Code Example

```js
RectAreaLightUniformsLib.init(); // only relevant for WebGLRenderer
THREE.RectAreaLightNode.setLTC( RectAreaLightTexturesLib.init() ); //  only relevant for WebGPURenderer
const intensity = 1; const width = 10; const height = 10;
const rectLight = new THREE.RectAreaLight( 0xffffff, intensity, width, height );
rectLight.position.set( 5, 5, 0 );
rectLight.lookAt( 0, 0, 0 );
scene.add( rectLight )
```

<a id="Constructor"></a>

## Constructor

### new RectAreaLight( color : number | Color | string, intensity : number, width : number, height : number )

Constructs a new area light.

**color**

The light's color.

Default is `0xffffff`.

**intensity**

The light's strength/intensity.

Default is `1`.

**width**

The width of the light.

Default is `10`.

**height**

The height of the light.

Default is `10`.

<a id="Properties"></a>

## Properties

<a id="height"></a>

### .height : number

The height of the light.

Default is `10`.

<a id="isRectAreaLight"></a>

### .isRectAreaLight : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="power"></a>

### .power : number

The light's power. Power is the luminous power of the light measured in lumens (lm). Changing the power will also change the light's intensity.

<a id="width"></a>

### .width : number

The width of the light.

Default is `10`.

<a id="Source"></a>

## Source

[src/lights/RectAreaLight.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/lights/RectAreaLight.js)
