> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-UVsDebug.html.md) · [API online](https://threejs.org/docs/pages/module-UVsDebug.html)

<a id="UVsDebug"></a>

# UVsDebug

<a id="Import"></a>

## Import

UVsDebug is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { UVsDebug } from 'three/addons/utils/UVsDebug.js';
```

<a id="Methods"></a>

## Methods

### .UVsDebug( geometry : BufferGeometry, size : number ) : HTMLCanvasElement (inner)

Function for "unwrapping" and debugging three.js geometries UV mapping.

```js
document.body.appendChild( UVsDebug( new THREE.SphereGeometry() ) );
```

**geometry**

The geometry whose uv coordinates should be inspected.

**size**

The size of the debug canvas.

Default is `1024`.

**Returns:** A canvas element with visualized uv coordinates.

<a id="Source"></a>

## Source

[examples/jsm/utils/UVsDebug.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/UVsDebug.js)
