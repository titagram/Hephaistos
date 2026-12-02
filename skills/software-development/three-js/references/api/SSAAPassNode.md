> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SSAAPassNode.html.md) · [API online](https://threejs.org/docs/pages/SSAAPassNode.html)

*Inheritance: EventDispatcher → Node → PassNode →*

<a id="SSAAPassNode"></a>

# SSAAPassNode

A special render pass node that renders the scene with SSAA (Supersampling Anti-Aliasing). This manual SSAA approach re-renders the scene ones for each sample with camera jitter and accumulates the results.

This node produces a high-quality anti-aliased output but is also extremely expensive because of its brute-force approach of re-rendering the entire scene multiple times.

Reference: [https://en.wikipedia.org/wiki/Supersampling](https://en.wikipedia.org/wiki/Supersampling)

<a id="Import"></a>

## Import

SSAAPassNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ssaaPass } from 'three/addons/tsl/display/SSAAPassNode.js';
```

<a id="Constructor"></a>

## Constructor

### new SSAAPassNode( scene : Scene, camera : Camera )

Constructs a new SSAA pass node.

**scene**

The scene to render.

**camera**

The camera to render the scene with.

<a id="Properties"></a>

## Properties

<a id="isSSAAPassNode"></a>

### .isSSAAPassNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="sampleLevel"></a>

### .sampleLevel : number

The sample level specified as n, where the number of samples is 2^n, so sampleLevel = 4, is 2^4 samples, 16.

Default is `4`.

<a id="sampleWeight"></a>

### .sampleWeight : UniformNode.<float>

A uniform node representing the sample weight.

Default is `1`.

<a id="unbiased"></a>

### .unbiased : boolean

Whether rounding errors should be mitigated or not.

Default is `true`.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources. This method should be called when the pass is no longer required.

**Overrides:** [PassNode#dispose](PassNode.md#dispose)

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : PassTextureNode

This method is used to setup the effect's MRT configuration and quad mesh.

**builder**

The current node builder.

**Overrides:** [PassNode#setup](https://threejs.org/docs/pages/PassNode.html#setup)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

This method is used to render the SSAA effect once per frame.

**frame**

The current node frame.

**Overrides:** [PassNode#updateBefore](https://threejs.org/docs/pages/PassNode.html#updateBefore)

<a id="Source"></a>

## Source

[examples/jsm/tsl/display/SSAAPassNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/display/SSAAPassNode.js)
