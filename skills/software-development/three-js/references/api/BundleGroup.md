> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BundleGroup.html.md) · [API online](https://threejs.org/docs/pages/BundleGroup.html)

*Inheritance: EventDispatcher → Object3D → Group →*

<a id="BundleGroup"></a>

# BundleGroup

A specialized group which enables applications access to the Render Bundle API of WebGPU. The group with all its descendant nodes are considered as one render bundle and processed as such by the renderer.

Only renderable 3D objects are allowed in a bundle group. Other types like lights are not supported and must be added to the scene outside of the group.

This module is only fully supported by `WebGPURenderer` with a WebGPU backend. With a WebGL backend, the group can technically be rendered but without any performance improvements.

<a id="Constructor"></a>

## Constructor

### new BundleGroup()

Constructs a new bundle group.

<a id="Properties"></a>

## Properties

<a id="isBundleGroup"></a>

### .isBundleGroup : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="needsUpdate"></a>

### .needsUpdate : boolean

Set this property to `true` when the bundle group has changed.

Default is `false`.

<a id="static"></a>

### .static : boolean

Whether the bundle is static or not. When set to `true`, the structure is assumed to be static and does not change. E.g. no new objects are added to the group.

If a change is required, an update can still be forced by setting the `needsUpdate` flag to `true`.

Default is `true`.

**Overrides:** [Group#static](https://threejs.org/docs/pages/Group.html#static)

<a id="type"></a>

### .type : string (readonly)

This property is only relevant for detecting types during serialization/deserialization. It should always match the class name.

Default is `'BundleGroup'`.

**Overrides:** [Group#type](https://threejs.org/docs/pages/Group.html#type)

<a id="version"></a>

### .version : number (readonly)

The bundle group's version.

Default is `0`.

<a id="Source"></a>

## Source

[src/renderers/common/BundleGroup.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/BundleGroup.js)
