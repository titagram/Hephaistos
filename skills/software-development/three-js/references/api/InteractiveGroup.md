> Three.js r187 · Addons / Interactive · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InteractiveGroup.html.md) · [API online](https://threejs.org/docs/pages/InteractiveGroup.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="InteractiveGroup"></a>

# InteractiveGroup

This class can be used to group 3D objects in an interactive group. The group itself can listen to Pointer, Mouse or XR controller events to detect selections of descendant 3D objects. If a 3D object is selected, the respective event is going to dispatched to it.

## Code Example

```js
const group = new InteractiveGroup();
group.listenToPointerEvents( renderer, camera );
group.listenToXRControllerEvents( controller1 );
group.listenToXRControllerEvents( controller2 );
scene.add( group );
// now add objects that should be interactive
group.add( mesh1, mesh2, mesh3 );
```

<a id="Import"></a>

## Import

InteractiveGroup is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { InteractiveGroup } from 'three/addons/interactive/InteractiveGroup.js';
```

<a id="Constructor"></a>

## Constructor

### new InteractiveGroup()

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera used for raycasting.

Default is `null`.

<a id="controllers"></a>

### .controllers : Array.<Group>

An array of XR controllers.

<a id="element"></a>

### .element : HTMLElement

The internal raycaster.

Default is `null`.

<a id="raycaster"></a>

### .raycaster : Raycaster

The internal raycaster.

<a id="Methods"></a>

## Methods

### .disconnect()

Disconnects this interactive group from the DOM and all XR controllers.

<a id="disconnectXrControllerEvents"></a>

### .disconnectXrControllerEvents()

Disconnects this interactive group from all XR controllers.

<a id="disconnectionPointerEvents"></a>

### .disconnectionPointerEvents()

Disconnects this interactive group from all Pointer and Mouse Events.

<a id="listenToPointerEvents"></a>

### .listenToPointerEvents( renderer : WebGPURenderer | WebGLRenderer, camera : Camera )

Calling this method makes sure the interactive group listens to Pointer and Mouse events. The target is the `domElement` of the given renderer. The camera is required for the internal raycasting so 3D objects can be detected based on the events.

**renderer**

The renderer.

**camera**

The camera.

<a id="listenToXRControllerEvents"></a>

### .listenToXRControllerEvents( controller : Group )

Calling this method makes sure the interactive group listens to events of the given XR controller.

**controller**

The XR controller.

<a id="Source"></a>

## Source

[examples/jsm/interactive/InteractiveGroup.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/interactive/InteractiveGroup.js)
