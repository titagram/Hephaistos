> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BarrierNode.html.md) · [API online](https://threejs.org/docs/pages/BarrierNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="BarrierNode"></a>

# BarrierNode

Represents a GPU control barrier that synchronizes compute operations within a given scope.

This node can only be used with a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new BarrierNode( scope : string )

Constructs a new barrier node.

**scope**

The scope defines the behavior of the node.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/BarrierNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/BarrierNode.js)
