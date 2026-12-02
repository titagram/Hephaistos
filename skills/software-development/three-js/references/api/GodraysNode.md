> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GodraysNode.html.md) · [API online](https://threejs.org/docs/pages/GodraysNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="GodraysNode"></a>

# GodraysNode

Post-Processing node for apply Screen-space raymarched godrays to a scene.

After the godrays have been computed, it's recommened to apply a Bilateral Blur to the result to mitigate raymarching and noise artifacts.

The composite with the scene pass is ideally done with `depthAwareBlend()`, which mitigates aliasing and light leaking.

Limitations:

*   Only point and directional lights are currently supported.
*   The effect requires a full shadow setup. Meaning shadows must be enabled in the renderer, 3D objects must cast and receive shadows and the main light must cast shadows.

Reference: This Node is a part of [three-good-godrays](https://github.com/Ameobea/three-good-godrays).

## Code Example

```js
const godraysPass = godrays( scenePassDepth, camera, light );
const blurPass = bilateralBlur( godraysPassColor ); // optional blur
const outputBlurred = depthAwareBlend( scenePassColor, blurPassColor, scenePassDepth, camera, { blendColor, edgeRadius, edgeStrength } ); // composite
```

<a id="Import"></a>

## Import

GodraysNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { godrays } from 'three/addons/tsl/display/GodraysNode.js';
```

<a id="Constructor"></a>

## Constructor

### new GodraysNode( depthNode : TextureNode, camera : Camera, light : DirectionalLight | PointLight )

Constructs a new Godrays node.

**depthNode**

A texture node that represents the scene's depth.

**camera**

The camera the scene is rendered with.

**light**

The light the godrays are rendered for.

<a id="Properties"></a>

## Properties

<a id="density"></a>

### .density : UniformNode.<float>

The rate of accumulation for the godrays. Higher values roughly equate to more humid air/denser fog.

Default is `0.7`.

<a id="depthNode"></a>

### .depthNode : TextureNode

A node that represents the beauty pass's depth.

<a id="distanceAttenuation"></a>

### .distanceAttenuation : UniformNode.<float>

Higher values decrease the accumulation of godrays the further away they are from the light source.

Default is `2`.

<a id="maxDensity"></a>

### .maxDensity : UniformNode.<float>

The maximum density of the godrays. Limits the maximum brightness of the godrays.

Default is `0.5`.

<a id="raymarchSteps"></a>

### .raymarchSteps : UniformNode.<uint>

The number of raymarching steps

Default is `60`.

<a id="resolutionScale"></a>

### .resolutionScale : number

The resolution scale.

<a id="updateBeforeType"></a>

### .updateBeforeType : string

The `updateBeforeType` is set to `NodeUpdateType.FRAME` since the node renders its effect once per frame in `updateBefore()`.

Default is `'frame'`.

**Overrides:** [Node#updateBeforeType](Node.md#updateBeforeType)

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the effect is no longer required.

**Overrides:** [Node#dispose](Node.md#dispose)

<a id="getTextureNode"></a>

### .getTextureNode() : PassTextureNode

Returns the result of the effect as a texture node.

**Returns:** A texture node that represents the result of the effect.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Sets the size of the effect.

**width**

The width of the effect.

**height**

The height of the effect.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : PassTextureNode

This method is used to setup the effect's TSL code.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to render the effect once per frame.

**frame**

The current node frame.

**Overrides:** [Node#updateBefore](Node.md#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/GodraysNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/GodraysNode.js)
