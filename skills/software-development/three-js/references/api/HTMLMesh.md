> Three.js r187 · Addons / Interactive · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/HTMLMesh.html.md) · [API online](https://threejs.org/docs/pages/HTMLMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="HTMLMesh"></a>

# HTMLMesh

This class can be used to render a DOM element onto a canvas and use it as a texture for a plane mesh.

A typical use case for this class is to render the GUI of `lil-gui` as a texture so it is compatible for VR.

## Code Example

```js
const gui = new GUI( { width: 300 } ); // create lil-gui instance
const mesh = new HTMLMesh( gui.domElement );
scene.add( mesh );
```

<a id="Import"></a>

## Import

HTMLMesh is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { HTMLMesh } from 'three/addons/interactive/HTMLMesh.js';
```

<a id="Constructor"></a>

## Constructor

### new HTMLMesh( dom : HTMLElement )

Constructs a new HTML mesh.

**dom**

The DOM element to display as a plane mesh.

<a id="Methods"></a>

## Methods

### .dispose()

Frees the GPU-related resources allocated by this instance and removes all event listeners. Call this method whenever this instance is no longer used in your app.

**Overrides:** [Mesh#dispose](https://threejs.org/docs/pages/Mesh.html#dispose)

<a id="Source"></a>

## Source

[examples/jsm/interactive/HTMLMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/interactive/HTMLMesh.js)
