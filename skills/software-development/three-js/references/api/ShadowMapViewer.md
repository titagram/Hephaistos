> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ShadowMapViewer.html.md) · [API online](https://threejs.org/docs/pages/ShadowMapViewer.html)

<a id="ShadowMapViewer"></a>

# ShadowMapViewer

This is a helper for visualising a given light's shadow map. It works for shadow casting lights: DirectionalLight and SpotLight. It renders out the shadow map and displays it on a HUD.

This module can only be used with [WebGLRenderer](WebGLRenderer.md). When using [WebGPURenderer](WebGPURenderer.md), import the class from `ShadowMapViewerGPU.js`.

## Code Example

```js
const lightShadowMapViewer = new ShadowMapViewer( light );
lightShadowMapViewer.position.x = 10;
lightShadowMapViewer.position.y = SCREEN_HEIGHT - ( SHADOW_MAP_HEIGHT / 4 ) - 10;
lightShadowMapViewer.size.width = SHADOW_MAP_WIDTH / 4;
lightShadowMapViewer.size.height = SHADOW_MAP_HEIGHT / 4;
lightShadowMapViewer.update();
```

<a id="Import"></a>

## Import

ShadowMapViewer is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { ShadowMapViewer } from 'three/addons/utils/ShadowMapViewer.js';
```

<a id="Constructor"></a>

## Constructor

### new ShadowMapViewer( light : Light )

Constructs a new shadow map viewer.

**light**

The shadow casting light.

<a id="Properties"></a>

## Properties

<a id="enabled"></a>

### .enabled : boolean

Whether to display the shadow map viewer or not.

Default is `true`.

<a id="position"></a>

### .position : Object

The position of the viewer. When changing this property, make sure to call [ShadowMapViewer#update](#update).

Default is `true`.

<a id="size"></a>

### .size : Object

The size of the viewer. When changing this property, make sure to call [ShadowMapViewer#update](#update).

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : WebGLRenderer )

Renders the viewer. This method must be called in the app's animation loop.

**renderer**

The renderer.

### .update()

Updates the viewer.

<a id="updateForWindowResize"></a>

### .updateForWindowResize()

Resizes the viewer. This method should be called whenever the app's window is resized.

<a id="Source"></a>

## Source

[examples/jsm/utils/ShadowMapViewer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/ShadowMapViewer.js)
