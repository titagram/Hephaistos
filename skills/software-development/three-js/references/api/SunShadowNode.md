> Three.js r187 · Addons / Lights · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SunShadowNode.html.md) · [API online](https://threejs.org/docs/pages/SunShadowNode.html)

*Inheritance: EventDispatcher → Node → ShadowBaseNode → ShadowNode →*

<a id="SunShadowNode"></a>

# SunShadowNode

Represents the cascaded shadow map of a [SunLight](SunLight.md).

The two cascade cameras are fitted by [SunLightShadow](SunLightShadow.md) and rendered into the viewports of a single shadow map atlas. Each fragment walks the cascades back to front, blending across the fade bands between them.

<a id="Import"></a>

## Import

SunShadowNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { sunShadow } from 'three/addons/lights/SunShadowNode.js';
```

<a id="Constructor"></a>

## Constructor

### new SunShadowNode( light : SunLight, shadow : SunLightShadow )

Constructs a new sun shadow node.

**light**

The shadow casting sun light.

**shadow**

An optional sun light shadow.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="renderShadow"></a>

### .renderShadow( frame : NodeFrame )

Renders the two cascades into the viewports of the shadow map atlas.

**frame**

A reference to the current node frame.

**Overrides:** [ShadowNode#renderShadow](ShadowNode.md#renderShadow)

<a id="setupRenderTarget"></a>

### .setupRenderTarget( shadow : SunLightShadow, builder : NodeBuilder ) : Object

Overwrites the default implementation to size the render target as the cascade atlas.

**shadow**

The light shadow object.

**builder**

A reference to the current node builder.

**Returns:** An object containing the shadow map and depth texture.

<a id="setupShadow"></a>

### .setupShadow( builder : NodeBuilder ) : Node.<float>

Sets up the atlas render target and shadow output node.

**builder**

A reference to the current node builder.

**Overrides:** [ShadowNode#setupShadow](ShadowNode.md#setupShadow)

**Returns:** The shadow output node.

<a id="vsmPass"></a>

### .vsmPass( renderer : Renderer )

Overwritten as a no-op since VSM is not supported for cascaded shadow maps.

**renderer**

A reference to the current renderer.

**Overrides:** [ShadowNode#vsmPass](ShadowNode.md#vsmPass)

<a id="Source"></a>

## Source

[examples/jsm/lights/SunShadowNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/lights/SunShadowNode.js)
