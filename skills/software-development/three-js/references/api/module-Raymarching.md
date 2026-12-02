> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-Raymarching.html.md) · [API online](https://threejs.org/docs/pages/module-Raymarching.html)

<a id="Raymarching"></a>

# Raymarching

<a id="Import"></a>

## Import

Raymarching is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RaymarchingBox } from 'three/addons/tsl/utils/Raymarching.js';
```

## Static Methods

<a id="RaymarchingBox"></a>

### .RaymarchingBox( steps : number | Node, callback : function | FunctionNode )

TSL function for performing raymarching in a box-area using the specified number of steps and a callback function.

```js
RaymarchingBox( count, ( { positionRay } ) => {
} );
```

**steps**

The number of steps for raymarching.

**callback**

The callback function to execute at each step.

<a id="Source"></a>

## Source

[examples/jsm/tsl/utils/Raymarching.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/utils/Raymarching.js)
