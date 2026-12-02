> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-GroundedSkybox.html.md) · [API online](https://threejs.org/docs/pages/module-GroundedSkybox.html)

<a id="GroundedSkybox"></a>

# GroundedSkybox

<a id="Import"></a>

## Import

GroundedSkybox is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { getGroundProjectedNormal } from 'three/addons/tsl/utils/GroundedSkybox.js';
```

## Static Methods

<a id="getGroundProjectedNormal"></a>

### .getGroundProjectedNormal( radiusNode : Node.<float>, heightNode : Node.<float> ) : Node.<vec3>

Projects the world position onto a sphere whose bottom is clipped by a ground disk, then returns a vector usable for sampling an environment cube map.

**radiusNode**

The radius of the projection sphere. Must be large enough to ensure the scene's camera stays inside.

**heightNode**

The height is how far the camera that took the photo was above the ground. A larger value will magnify the downward part of the image.

**Returns:** A direction vector for sampling the environment cube map.

<a id="Source"></a>

## Source

[examples/jsm/tsl/utils/GroundedSkybox.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/utils/GroundedSkybox.js)
