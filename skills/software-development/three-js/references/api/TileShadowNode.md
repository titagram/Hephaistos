> Three.js r187 · Addons / TSL · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TileShadowNode.html.md) · [API online](https://threejs.org/docs/pages/TileShadowNode.html)

*Inheritance: EventDispatcher → Node → ShadowBaseNode →*

<a id="TileShadowNode"></a>

# TileShadowNode

A class that extends `ShadowBaseNode` to implement tiled shadow mapping. This allows splitting a shadow map into multiple tiles, each with its own light and camera, to improve shadow quality and performance for large scenes.

**Note:** This class does not support `VSMShadowMap` at the moment.

<a id="Import"></a>

## Import

TileShadowNode is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TileShadowNode } from 'three/addons/tsl/shadows/TileShadowNode.js';
```

<a id="Constructor"></a>

## Constructor

### new TileShadowNode( light : Light, options : Object )

Creates an instance of `TileShadowNode`.

**light**

The original light source used for shadow mapping.

**options**

Configuration options for the tiled shadow node.

Default is `{}`.

**tilesX**

The number of tiles along the X-axis.

Default is `2`.

**tilesY**

The number of tiles along the Y-axis.

Default is `2`.

**resolution**

The resolution of the shadow map.

**depthType**

The type of the tile depth texture. `UnsignedShortType` halves the memory when the depth range allows it.

Default is `UnsignedIntType`.

**debug**

Whether to enable debug mode.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="disposeLightsAndNodes"></a>

### .disposeLightsAndNodes()

Helper method to remove lights and associated nodes/targets. Used internally during dispose and potential re-initialization.

<a id="generateTiles"></a>

### .generateTiles( tilesX : number, tilesY : number ) : Array.<Object>

Generates the tiles for the shadow map based on the specified number of tiles along the X and Y axes.

**tilesX**

The number of tiles along the X-axis.

**tilesY**

The number of tiles along the Y-axis.

**Returns:** An array of tile objects, each containing the tile's bounds and index.

<a id="init"></a>

### .init( builder : Builder )

Initializes the tiled shadow node by creating lights, cameras, and shadow maps for each tile.

**builder**

The builder used to create render targets and other resources.

<a id="setup"></a>

### .setup( builder : Builder ) : Node

Sets up the shadow node for rendering.

**builder**

The builder used to set up the shadow node.

**Overrides:** [ShadowBaseNode#setup](https://threejs.org/docs/pages/ShadowBaseNode.html#setup)

**Returns:** A node representing the shadow value.

<a id="syncLightTransformation"></a>

### .syncLightTransformation( lwLight : LwLight, sourceLight : Light )

Synchronizes the transformation of a tile light with the source light.

**lwLight**

The tile light to synchronize.

**sourceLight**

The source light to copy transformations from.

### .update()

Updates the light transformations and shadow cameras for each tile.

**Overrides:** [ShadowBaseNode#update](https://threejs.org/docs/pages/ShadowBaseNode.html#update)

<a id="updateBefore"></a>

### .updateBefore( frame : NodeFrame )

The implementation performs the update of the shadow map if necessary.

**frame**

A reference to the current node frame.

**Overrides:** [ShadowBaseNode#updateBefore](https://threejs.org/docs/pages/ShadowBaseNode.html#updateBefore)

<a id="updateLightDirection"></a>

### .updateLightDirection()

Updates the initial light direction based on the light's target position.

<a id="updateShadow"></a>

### .updateShadow( frame : NodeFrame )

Updates the shadow map rendering.

**frame**

A reference to the current node frame.

<a id="Source"></a>

## Source

[examples/jsm/tsl/shadows/TileShadowNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/tsl/shadows/TileShadowNode.js)
