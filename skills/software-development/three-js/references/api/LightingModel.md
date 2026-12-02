> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LightingModel.html.md) · [API online](https://threejs.org/docs/pages/LightingModel.html)

<a id="LightingModel"></a>

# LightingModel

Abstract class for implementing lighting models. The module defines multiple methods that concrete lighting models can implement. These methods are executed at different points during the light evaluation process.

<a id="Constructor"></a>

## Constructor

### new LightingModel()

<a id="Methods"></a>

## Methods

<a id="ambientOcclusion"></a>

### .ambientOcclusion( builder : NodeBuilder ) (abstract)

This method is intended for implementing the ambient occlusion term. Unlike other methods, this method must be called manually by the lighting model in its indirect term.

**builder**

The current node builder.

<a id="direct"></a>

### .direct( lightData : Object, builder : NodeBuilder ) (abstract)

This method is intended for implementing the direct light term and executed during the build process of directional, point and spot light nodes.

**lightData**

The light data.

**builder**

The current node builder.

<a id="directRectArea"></a>

### .directRectArea( lightData : Object, builder : NodeBuilder ) (abstract)

This method is intended for implementing the direct light term for rect area light nodes.

**lightData**

The light data.

**builder**

The current node builder.

<a id="finish"></a>

### .finish( builder : NodeBuilder ) (abstract)

This method is intended for executing final tasks like final updates to the outgoing light.

**builder**

The current node builder.

<a id="indirect"></a>

### .indirect( builder : NodeBuilder ) (abstract)

This method is intended for implementing the indirect light term.

**builder**

The current node builder.

<a id="start"></a>

### .start( builder : NodeBuilder ) (abstract)

This method is intended for setting up lighting model and context data which are later used in the evaluation process.

**builder**

The current node builder.

<a id="Source"></a>

## Source

[src/nodes/core/LightingModel.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/LightingModel.js)
