> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StorageInstancedBufferAttribute.html.md) · [API online](https://threejs.org/docs/pages/StorageInstancedBufferAttribute.html)

*Inheritance: BufferAttribute → InstancedBufferAttribute →*

<a id="StorageInstancedBufferAttribute"></a>

# StorageInstancedBufferAttribute

This special type of instanced buffer attribute is intended for compute shaders. In earlier three.js versions it was only possible to update attribute data on the CPU via JavaScript and then upload the data to the GPU. With the new material system and renderer it is now possible to use compute shaders to compute the data for an attribute more efficiently on the GPU.

The idea is to create an instance of this class and provide it as an input to [StorageBufferNode](StorageBufferNode.md).

Note: This type of buffer attribute can only be used with `WebGPURenderer`.

<a id="Constructor"></a>

## Constructor

### new StorageInstancedBufferAttribute( count : number | TypedArray, itemSize : number, typeClass : TypedArray.constructor )

Constructs a new storage instanced buffer attribute.

**count**

The item count. It is also valid to pass a typed array as an argument. The subsequent parameters are then obsolete.

**itemSize**

The item size.

**typeClass**

A typed array constructor.

Default is `Float32Array`.

<a id="Properties"></a>

## Properties

<a id="isStorageInstancedBufferAttribute"></a>

### .isStorageInstancedBufferAttribute : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="Source"></a>

## Source

[src/renderers/common/StorageInstancedBufferAttribute.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/StorageInstancedBufferAttribute.js)
