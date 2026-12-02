> Three.js r187 · Addons / Modifiers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InstancedFlow.html.md) · [API online](https://threejs.org/docs/pages/InstancedFlow.html)

*Inheritance: Flow →*

<a id="InstancedFlow"></a>

# InstancedFlow

An instanced version of [Flow](Flow.md) for making meshes bend around curves, where the instances are placed on the curve.

This module can only be used with [WebGLRenderer](WebGLRenderer.md).

<a id="Import"></a>

## Import

InstancedFlow is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { InstancedFlow } from 'three/addons/modifiers/CurveModifier.js';
```

<a id="Constructor"></a>

## Constructor

### new InstancedFlow( count : number, curveCount : number, geometry : Geometry, material : Material )

Constructs a new InstancedFlow instance.

**count**

The number of instanced elements.

**curveCount**

The number of curves to preallocate for.

**geometry**

The geometry to use for the instanced mesh.

**material**

The material to use for the instanced mesh.

<a id="Classes"></a>

## Classes

[InstancedFlow](InstancedFlow.md)

<a id="Methods"></a>

## Methods

<a id="moveIndividualAlongCurve"></a>

### .moveIndividualAlongCurve( index : number, offset : number )

Move an individual element along the curve by a specific amount.

**index**

Which element to update.

**offset**

The offset.

<a id="setCurve"></a>

### .setCurve( index : number, curveNo : number )

Select which curve to use for an element.

**index**

The index of the instanced element to update.

**curveNo**

The index of the curve it should use.

<a id="writeChanges"></a>

### .writeChanges( index : number )

The extra information about which curve and curve position is stored in the translation components of the matrix for the instanced objects This writes that information to the matrix and marks it as needing update.

**index**

The index of tge instanced element to update.

<a id="Source"></a>

## Source

[examples/jsm/modifiers/CurveModifier.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/modifiers/CurveModifier.js)
