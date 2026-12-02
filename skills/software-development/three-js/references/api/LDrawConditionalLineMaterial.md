> Three.js r187 · Addons / Materials · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LDrawConditionalLineMaterial.html.md) · [API online](https://threejs.org/docs/pages/LDrawConditionalLineMaterial.html)

*Inheritance: EventDispatcher → Material → ShaderMaterial →*

<a id="LDrawConditionalLineMaterial"></a>

# LDrawConditionalLineMaterial

A special line material for meshes loaded via [LDrawLoader](LDrawLoader.md).

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `LDrawConditionalLineNodeMaterial.js`.

<a id="Import"></a>

## Import

LDrawConditionalLineMaterial is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { LDrawConditionalLineMaterial } from 'three/addons/materials/LDrawConditionalLineMaterial.js';
```

<a id="Constructor"></a>

## Constructor

### new LDrawConditionalLineMaterial( parameters : Object )

Constructs a new conditional line material.

**parameters**

An object with one or more properties defining the material's appearance. Any property of the material (including any property from inherited materials) can be passed in here. Color values can be passed any type of value accepted by [Color#set](Color.md#set).

<a id="Properties"></a>

## Properties

<a id="color"></a>

### .color : Color

The material's color.

Default is `(1,1,1)`.

<a id="isLDrawConditionalLineMaterial"></a>

### .isLDrawConditionalLineMaterial : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="opacity"></a>

### .opacity : number

The material's opacity.

Default is `1`.

**Overrides:** [ShaderMaterial#opacity](https://threejs.org/docs/pages/ShaderMaterial.html#opacity)

<a id="Source"></a>

## Source

[examples/jsm/materials/LDrawConditionalLineMaterial.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/materials/LDrawConditionalLineMaterial.js)
