> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MapControls.html.md) · [API online](https://threejs.org/docs/pages/MapControls.html)

*Inheritance: EventDispatcher → Controls → OrbitControls →*

<a id="MapControls"></a>

# MapControls

This class is intended for transforming a camera over a map from bird's eye perspective. The class shares its implementation with [OrbitControls](OrbitControls.md) but uses a specific preset for mouse/touch interaction and disables screen space panning by default.

*   Orbit: Right mouse, or left mouse + ctrl/meta/shiftKey / touch: two-finger rotate.
*   Zoom: Middle mouse, or mousewheel / touch: two-finger spread or squish.
*   Pan: Left mouse, or arrow keys / touch: one-finger move.

<a id="Import"></a>

## Import

MapControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { MapControls } from 'three/addons/controls/MapControls.js';
```

<a id="Constructor"></a>

## Constructor

### new MapControls()

<a id="Properties"></a>

## Properties

<a id="mouseButtons"></a>

### .mouseButtons : Object

This object contains references to the mouse actions used by the controls.

```js
controls.mouseButtons = {
	LEFT: THREE.MOUSE.PAN,
	MIDDLE: THREE.MOUSE.DOLLY,
	RIGHT: THREE.MOUSE.ROTATE
}
```

**Overrides:** [OrbitControls#mouseButtons](OrbitControls.md#mouseButtons)

<a id="screenSpacePanning"></a>

### .screenSpacePanning : boolean

Overwritten and set to `false` to pan orthogonal to world-space direction `camera.up`.

Default is `false`.

**Overrides:** [OrbitControls#screenSpacePanning](OrbitControls.md#screenSpacePanning)

<a id="touches"></a>

### .touches : Object

This object contains references to the touch actions used by the controls.

```js
controls.mouseButtons = {
	ONE: THREE.TOUCH.PAN,
	TWO: THREE.TOUCH.DOLLY_ROTATE
}
```

**Overrides:** [OrbitControls#touches](OrbitControls.md#touches)

<a id="Source"></a>

## Source

[examples/jsm/controls/MapControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/MapControls.js)
