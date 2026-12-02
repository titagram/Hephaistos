> Three.js r187 · Addons / Misc · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Gyroscope.html.md) · [API online](https://threejs.org/docs/pages/Gyroscope.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Gyroscope"></a>

# Gyroscope

A special type of 3D object that takes a position from the scene graph hierarchy but uses its local rotation as world rotation. It works like real-world gyroscope - you can move it around using hierarchy while its orientation stays fixed with respect to the world.

<a id="Import"></a>

## Import

Gyroscope is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { Gyroscope } from 'three/addons/misc/Gyroscope.js';
```

<a id="Constructor"></a>

## Constructor

### new Gyroscope()

Constructs a new gyroscope.

<a id="Source"></a>

## Source

[examples/jsm/misc/Gyroscope.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/misc/Gyroscope.js)
