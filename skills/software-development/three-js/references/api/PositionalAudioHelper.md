> Three.js r187 · Addons / Helpers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PositionalAudioHelper.html.md) · [API online](https://threejs.org/docs/pages/PositionalAudioHelper.html)

*Inheritance: EventDispatcher → Object3D → Line →*

<a id="PositionalAudioHelper"></a>

# PositionalAudioHelper

This helper displays the directional cone of a positional audio.

`PositionalAudioHelper` must be added as a child of the positional audio.

## Code Example

```js
const positionalAudio = new THREE.PositionalAudio( listener );
positionalAudio.setDirectionalCone( 180, 230, 0.1 );
scene.add( positionalAudio );
const helper = new PositionalAudioHelper( positionalAudio );
positionalAudio.add( helper );
```

<a id="Import"></a>

## Import

PositionalAudioHelper is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { PositionalAudioHelper } from 'three/addons/helpers/PositionalAudioHelper.js';
```

<a id="Constructor"></a>

## Constructor

### new PositionalAudioHelper( audio : PositionalAudio, range : number, divisionsInnerAngle : number, divisionsOuterAngle : number )

Constructs a new positional audio helper.

**audio**

The audio to visualize.

**range**

The range of the directional cone.

Default is `1`.

**divisionsInnerAngle**

The number of divisions of the inner part of the directional cone.

Default is `16`.

**divisionsOuterAngle**

The number of divisions of the outer part of the directional cone.

Default is `2`.

<a id="Properties"></a>

## Properties

<a id="audio"></a>

### .audio : PositionalAudio

The audio to visualize.

<a id="divisionsInnerAngle"></a>

### .divisionsInnerAngle : number

The number of divisions of the inner part of the directional cone.

Default is `16`.

<a id="divisionsOuterAngle"></a>

### .divisionsOuterAngle : number

The number of divisions of the outer part of the directional cone.

Default is `2`.

<a id="range"></a>

### .range : number

The range of the directional cone.

Default is `1`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Line#dispose](https://threejs.org/docs/pages/Line.html#dispose)

### .update()

Updates the helper. This method must be called whenever the directional cone of the positional audio is changed.

<a id="Source"></a>

## Source

[examples/jsm/helpers/PositionalAudioHelper.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/helpers/PositionalAudioHelper.js)
