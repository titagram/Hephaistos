> Three.js r187 · Addons / Environments · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/RoomEnvironment.html.md) · [API online](https://threejs.org/docs/pages/RoomEnvironment.html)

*Inheritance: EventDispatcher → Object3D → Scene →*

<a id="RoomEnvironment"></a>

# RoomEnvironment

This class represents a scene with a basic room setup that can be used as input for [PMREMGenerator#fromScene](PMREMGenerator.md#fromScene). The resulting PMREM represents the room's lighting and can be used for Image Based Lighting by assigning it to [Scene#environment](Scene.md#environment) or directly as an environment map to PBR materials.

The implementation is based on the [EnvironmentScene](https://github.com/google/model-viewer/blob/master/packages/model-viewer/src/three-components/EnvironmentScene.ts) component from the `model-viewer` project.

## Code Example

```js
const environment = new RoomEnvironment();
const pmremGenerator = new THREE.PMREMGenerator( renderer );
const envMap = pmremGenerator.fromScene( environment ).texture;
scene.environment = envMap;
```

<a id="Import"></a>

## Import

RoomEnvironment is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
```

<a id="Constructor"></a>

## Constructor

### new RoomEnvironment()

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the environment is no longer required.

**Overrides:** [Scene#dispose](https://threejs.org/docs/pages/Scene.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/environments/RoomEnvironment.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/environments/RoomEnvironment.js)
