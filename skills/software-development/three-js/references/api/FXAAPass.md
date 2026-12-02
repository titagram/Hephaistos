> Three.js r187 · Addons / Postprocessing · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FXAAPass.html.md) · [API online](https://threejs.org/docs/pages/FXAAPass.html)

*Inheritance: Pass → ShaderPass →*

<a id="FXAAPass"></a>

# FXAAPass

A pass for applying FXAA.

## Code Example

```js
const fxaaPass = new FXAAPass();
composer.addPass( fxaaPass );
```

<a id="Import"></a>

## Import

FXAAPass is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { FXAAPass } from 'three/addons/postprocessing/FXAAPass.js';
```

<a id="Constructor"></a>

## Constructor

### new FXAAPass()

Constructs a new FXAA pass.

<a id="Methods"></a>

## Methods

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the pass.

**width**

The width to set.

**height**

The height to set.

**Overrides:** [ShaderPass#setSize](https://threejs.org/docs/pages/ShaderPass.html#setSize)

<a id="Source"></a>

## Source

[examples/jsm/postprocessing/FXAAPass.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/postprocessing/FXAAPass.js)
