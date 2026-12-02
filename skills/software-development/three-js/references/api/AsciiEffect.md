> Three.js r187 · Addons / Effects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AsciiEffect.html.md) · [API online](https://threejs.org/docs/pages/AsciiEffect.html)

<a id="AsciiEffect"></a>

# AsciiEffect

A class that creates an ASCII effect.

The ASCII generation is based on [jsascii](https://github.com/hassadee/jsascii/blob/master/jsascii.js).

<a id="Import"></a>

## Import

AsciiEffect is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { AsciiEffect } from 'three/addons/effects/AsciiEffect.js';
```

<a id="Constructor"></a>

## Constructor

### new AsciiEffect( renderer : WebGLRenderer, charSet : string, options : AsciiEffect~Options )

Constructs a new ASCII effect.

**renderer**

The renderer.

**charSet**

The char set.

Default is `' .:-=+*#%@'`.

**options**

The configuration parameter.

<a id="Properties"></a>

## Properties

<a id="domElement"></a>

### .domElement : HTMLDivElement

The DOM element of the effect. This element must be used instead of the default [WebGLRenderer#domElement](WebGLRenderer.md#domElement).

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

When using this effect, this method should be called instead of the default [WebGLRenderer#render](WebGLRenderer.md#render).

**scene**

The scene to render.

**camera**

The camera.

<a id="setSize"></a>

### .setSize( w : number, h : number )

Resizes the effect.

**w**

The width of the effect in logical pixels.

**h**

The height of the effect in logical pixels.

## Type Definitions

<a id="Options"></a>

### .Options

This type represents configuration settings of `AsciiEffect`.

**resolution**  
number

A higher value leads to more details.

Default is `0.15`.

**scale**  
number

The scale of the effect.

Default is `1`.

**color**  
boolean

Whether colors should be enabled or not. Better quality but slows down rendering.

Default is `false`.

**alpha**  
boolean

Whether transparency should be enabled or not.

Default is `false`.

**block**  
boolean

Whether blocked characters should be enabled or not.

Default is `false`.

**invert**  
boolean

Whether colors should be inverted or not.

Default is `false`.

**strResolution**  
'low' | 'medium' | 'high'

The string resolution.

Default is `'low'`.

<a id="Source"></a>

## Source

[examples/jsm/effects/AsciiEffect.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/effects/AsciiEffect.js)
