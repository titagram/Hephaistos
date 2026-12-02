> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OITPassNode.html.md) · [API online](https://threejs.org/docs/pages/OITPassNode.html)

*Inheritance: EventDispatcher → Node → PassNode →*

<a id="OITPassNode"></a>

# OITPassNode

A render pass node that renders the scene with Order-Independent Transparency based on the Weighted Blended OIT technique by McGuire and Bavoil.

Transparent objects are rendered in a separate pass into two accumulation targets (a weighted color sum and the pixel's revealage) which are then composited over the rest of the scene. Since the result does not depend on the draw order, artifacts from sorting-based transparency like popping or incorrectly resolved intersecting geometry are avoided.

Only transparent materials using `NormalBlending` and no transmission qualify for OIT. All other objects are rendered as usual.

MSAA is only supported with the WebGPU backend.

MRT configurations assigned via `setMRT()` apply to the default pass only. OIT-qualified objects contribute to the color output but not to custom MRT outputs since a pixel may accumulate multiple transparent surfaces.

References:

*   [https://jcgt.org/published/0002/02/09/](https://jcgt.org/published/0002/02/09/)
*   [https://casual-effects.blogspot.com/2014/03/weighted-blended-order-independent.html](https://casual-effects.blogspot.com/2014/03/weighted-blended-order-independent.html)

## Code Example

```js
const renderPipeline = new THREE.RenderPipeline( renderer );
renderPipeline.outputNode = oitPass( scene, camera );
```

<a id="Import"></a>

## Import

OITPassNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { oitPass } from 'three/addons/tsl/display/OITPassNode.js';
```

<a id="Constructor"></a>

## Constructor

### new OITPassNode( scene : Scene, camera : Camera, options : Object )

Constructs a new OIT pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

**options**

Options for the internal render target.

Default is `{}`.

<a id="Properties"></a>

## Properties

<a id="isOITPassNode"></a>

### .isOITPassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="weightNode"></a>

### .weightNode : Node.<float>

The depth-based weight of a transparent fragment, see equations (7) to (9) in the paper. When `null`, equation (9) is used. Must be assigned before the first render.

Default is `null`.

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/OITPassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/OITPassNode.js)
