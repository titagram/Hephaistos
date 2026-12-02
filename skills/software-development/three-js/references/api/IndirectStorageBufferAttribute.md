> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/IndirectStorageBufferAttribute.html.md) · [API online](https://threejs.org/docs/pages/IndirectStorageBufferAttribute.html)

*Inheritance: BufferAttribute → StorageBufferAttribute →*

<a id="IndirectStorageBufferAttribute"></a>

# IndirectStorageBufferAttribute

This special type of buffer attribute is intended for compute shaders. It can be used to encode draw parameters for indirect draw calls.

Note: This type of buffer attribute can only be used with `WebGPURenderer` and a WebGPU backend.

<a id="Constructor"></a>

## Constructor

### new IndirectStorageBufferAttribute( count : number | Uint32Array, itemSize : number )

Constructs a new storage buffer attribute.

**count**

The item count. It is also valid to pass a `Uint32Array` as an argument. The subsequent parameter is then obsolete.

**itemSize**

The item size.

<a id="Properties"></a>

## Properties

<a id="isIndirectStorageBufferAttribute"></a>

### .isIndirectStorageBufferAttribute : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/renderers/common/IndirectStorageBufferAttribute.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/IndirectStorageBufferAttribute.js)
