> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeFrame.html.md) · [API online](https://threejs.org/docs/pages/NodeFrame.html)

<a id="NodeFrame"></a>

# NodeFrame

Management class for updating nodes. The module tracks metrics like the elapsed time, delta time, the render and frame ID to correctly call the node update methods [Node#updateBefore](Node.md#updateBefore), [Node#update](Node.md#update) and [Node#updateAfter](Node.md#updateAfter) depending on the node's configuration.

<a id="Constructor"></a>

## Constructor

### new NodeFrame()

Constructs a new node fame.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : Camera

A reference to the current camera.

Default is `null`.

<a id="compute"></a>

### .compute : ComputeNode

A reference to the current compute node.

Default is `null`.

<a id="deltaTime"></a>

### .deltaTime : number

The delta time in seconds.

Default is `0`.

<a id="frameId"></a>

### .frameId : number

The frame ID.

Default is `0`.

<a id="material"></a>

### .material : Material

A reference to the current material.

Default is `null`.

<a id="object"></a>

### .object : Object3D

A reference to the current 3D object.

Default is `null`.

<a id="renderId"></a>

### .renderId : number

The render ID.

Default is `0`.

<a id="renderer"></a>

### .renderer : Renderer

A reference to the current renderer.

Default is `null`.

<a id="scene"></a>

### .scene : Scene

A reference to the current scene.

Default is `null`.

<a id="time"></a>

### .time : number

The elapsed time in seconds.

Default is `0`.

<a id="updateAfterMap"></a>

### .updateAfterMap : WeakMap.<Node, Object>

Used to control the [Node#updateAfter](Node.md#updateAfter) call.

<a id="updateBeforeMap"></a>

### .updateBeforeMap : WeakMap.<Node, Object>

Used to control the [Node#updateBefore](Node.md#updateBefore) call.

<a id="updateMap"></a>

### .updateMap : WeakMap.<Node, Object>

Used to control the [Node#update](Node.md#update) call.

<a id="Methods"></a>

## Methods

### .update()

Updates the internal state of the node frame. This method is called by the renderer in its internal animation loop.

<a id="updateAfterNode"></a>

### .updateAfterNode( node : Node )

This method executes the [Node#updateAfter](Node.md#updateAfter) for the given node. It makes sure [Node#updateAfterType](Node.md#updateAfterType) is honored meaning the update is only executed once per frame, render or object depending on the update type.

**node**

The node that should be updated.

<a id="updateBeforeNode"></a>

### .updateBeforeNode( node : Node )

This method executes the [Node#updateBefore](Node.md#updateBefore) for the given node. It makes sure [Node#updateBeforeType](Node.md#updateBeforeType) is honored meaning the update is only executed once per frame, render or object depending on the update type.

**node**

The node that should be updated.

<a id="updateNode"></a>

### .updateNode( node : Node )

This method executes the [Node#update](Node.md#update) for the given node. It makes sure [Node#updateType](Node.md#updateType) is honored meaning the update is only executed once per frame, render or object depending on the update type.

**node**

The node that should be updated.

<a id="Source"></a>

## Source

[src/nodes/core/NodeFrame.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeFrame.js)
