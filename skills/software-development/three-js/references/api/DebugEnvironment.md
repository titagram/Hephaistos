> Three.js r187 · Addons / Environments · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/DebugEnvironment.html.md) · [API online](https://threejs.org/docs/pages/DebugEnvironment.html)

*Inheritance: EventDispatcher → Object3D → Scene →*

<a id="DebugEnvironment"></a>

# DebugEnvironment

This class represents a scene with a very basic room setup that can be used as input for [PMREMGenerator#fromScene](PMREMGenerator.md#fromScene). The resulting PMREM represents the room's lighting and can be used for Image Based Lighting by assigning it to [Scene#environment](Scene.md#environment) or directly as an environment map to PBR materials.

This class uses a simple room setup and should only be used for development purposes. A more appropriate setup for production is [RoomEnvironment](RoomEnvironment.md).

## Code Example

```js
const environment = new DebugEnvironment();
const pmremGenerator = new THREE.PMREMGenerator( renderer );
const envMap = pmremGenerator.fromScene( environment ).texture;
scene.environment = envMap;
```

<a id="Import"></a>

## Import

DebugEnvironment is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { DebugEnvironment } from 'three/addons/environments/DebugEnvironment.js';
```

<a id="Constructor"></a>

## Constructor

### new DebugEnvironment()

Constructs a new debug environment.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the environment is no longer required.

**Overrides:** [Scene#dispose](https://threejs.org/docs/pages/Scene.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/environments/DebugEnvironment.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/environments/DebugEnvironment.js)
