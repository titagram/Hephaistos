> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PointUVNode.html.md) · [API online](https://threejs.org/docs/pages/PointUVNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="PointUVNode"></a>

# PointUVNode

A node for representing the uv coordinates of points.

Can only be used with a WebGL backend. In WebGPU, point primitives always have the size of one pixel and can thus can't be used as sprite-like objects that display textures.

<a id="Constructor"></a>

## Constructor

### new PointUVNode()

Constructs a new point uv node.

<a id="Properties"></a>

## Properties

<a id="isPointUVNode"></a>

### .isPointUVNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/nodes/accessors/PointUVNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/PointUVNode.js)
