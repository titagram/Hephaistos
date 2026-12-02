> Three.js r187 · Core / Objects · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/LineLoop.html.md) · [API online](https://threejs.org/docs/pages/LineLoop.html)

*Inheritance: EventDispatcher → Object3D → Line →*

<a id="LineLoop"></a>

# LineLoop

A continuous line. This is nearly the same as [Line](Line.md) the only difference is that the last vertex is connected with the first vertex in order to close the line to form a loop.

<a id="Constructor"></a>

## Constructor

### new LineLoop( geometry : BufferGeometry, material : Material | Array.<Material> )

Constructs a new line loop.

**geometry**

The line geometry.

**material**

The line material.

<a id="Properties"></a>

## Properties

<a id="isLineLoop"></a>

### .isLineLoop : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/objects/LineLoop.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/objects/LineLoop.js)
