> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/QuadMesh.html.md) · [API online](https://threejs.org/docs/pages/QuadMesh.html)

*Inheritance: EventDispatcher → Object3D → Mesh →*

<a id="QuadMesh"></a>

# QuadMesh

This module is a helper for passes which need to render a full screen effect which is quite common in context of post processing.

The intended usage is to reuse a single quad mesh for rendering subsequent passes by just reassigning the `material` reference.

Note: This module can only be used with `WebGPURenderer`.

<a id="Constructor"></a>

## Constructor

### new QuadMesh( material : NodeMaterial )

Constructs a new quad mesh.

**material**

The material to render the quad mesh with.

<a id="Properties"></a>

## Properties

<a id="camera"></a>

### .camera : OrthographicCamera (readonly)

The camera to render the quad mesh with.

<a id="isQuadMesh"></a>

### .isQuadMesh : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="render"></a>

### .render( renderer : Renderer )

Renders the quad mesh

**renderer**

The renderer.

<a id="renderAsync"></a>

### .renderAsync( renderer : Renderer ) : Promise (async)

Async version of `render()`.

**renderer**

The renderer.

**Deprecated:** Yes

**Returns:** A Promise that resolves when the render has been finished.

<a id="Source"></a>

## Source

[src/renderers/common/QuadMesh.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/QuadMesh.js)
