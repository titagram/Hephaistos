> Three.js r187 · Addons / Interaction · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InteractionManager.html.md) · [API online](https://threejs.org/docs/pages/InteractionManager.html)

<a id="InteractionManager"></a>

# InteractionManager

Manages interaction for 3D objects independently of the scene graph.

For objects with an [HTMLTexture](HTMLTexture.md), the manager computes CSS `matrix3d` transforms each frame so the underlying HTML elements stay aligned with their meshes. Because the elements are children of the canvas, the browser dispatches pointer events to them natively.

## Code Example

```js
const interactions = new InteractionManager();
interactions.connect( renderer, camera );
// Objects live anywhere in the scene graph
scene.add( mesh );
// Register for interaction separately
interactions.add( mesh );
// In the animation loop
interactions.update();
```

<a id="Import"></a>

## Import

InteractionManager is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { InteractionManager } from 'three/addons/interaction/InteractionManager.js';
```

<a id="Constructor"></a>

## Constructor

### new InteractionManager()

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

The camera used for computing the element transforms.

Default is `null`.

<a id="element"></a>

### .element : HTMLCanvasElement

The canvas element.

Default is `null`.

<a id="objects"></a>

### .objects : Array.<Object3D>

The registered interactive objects.

<a id="Methods"></a>

## Methods

<a id="add"></a>

### .add( …objects : Object3D ) : this

Adds one or more objects to the manager.

**objects**

The objects to add.

<a id="connect"></a>

### .connect( renderer : WebGPURenderer | WebGLRenderer, camera : Camera )

Stores the renderer and camera needed for computing element transforms.

**renderer**

The renderer.

**camera**

The camera.

### .disconnect()

Disconnects this manager, clearing the renderer and camera references.

<a id="remove"></a>

### .remove( …objects : Object3D ) : this

Removes one or more objects from the manager.

**objects**

The objects to remove.

### .update()

Updates the element transforms for all registered objects. Call this once per frame in the animation loop.

<a id="Source"></a>

## Source

[examples/jsm/interaction/InteractionManager.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/interaction/InteractionManager.js)
