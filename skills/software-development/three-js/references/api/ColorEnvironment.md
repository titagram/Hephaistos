> Three.js r187 · Addons / Environments · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ColorEnvironment.html.md) · [API online](https://threejs.org/docs/pages/ColorEnvironment.html)

*Inheritance: EventDispatcher → Object3D → Scene →*

<a id="ColorEnvironment"></a>

# ColorEnvironment

This class represents a scene with a uniform color that can be used as input for [PMREMGenerator#fromScene](PMREMGenerator.md#fromScene). The resulting PMREM represents uniform ambient lighting and can be used for Image Based Lighting by assigning it to [Scene#environment](Scene.md#environment).

## Code Example

```js
const environment = new ColorEnvironment( 0x00ff00 );
const pmremGenerator = new THREE.PMREMGenerator( renderer );
const envMap = pmremGenerator.fromScene( environment ).texture;
scene.environment = envMap;
```

<a id="Import"></a>

## Import

ColorEnvironment is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ColorEnvironment } from 'three/addons/environments/ColorEnvironment.js';
```

<a id="Constructor"></a>

## Constructor

### new ColorEnvironment( color : number | Color )

Constructs a new color environment.

**color**

The color of the environment.

Default is `16777215`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the environment is no longer required.

**Overrides:** [Scene#dispose](https://threejs.org/docs/pages/Scene.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/environments/ColorEnvironment.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/environments/ColorEnvironment.js)
