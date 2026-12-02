> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StorageArrayElementNode.html.md) · [API online](https://threejs.org/docs/pages/StorageArrayElementNode.html)

*Inheritance: EventDispatcher → Node → ArrayElementNode →*

<a id="StorageArrayElementNode"></a>

# StorageArrayElementNode

This class enables element access on instances of [StorageBufferNode](StorageBufferNode.md). In most cases, it is indirectly used when accessing elements with the [StorageBufferNode#element](StorageBufferNode.md#element) method.

## Code Example

```js
const position = positionStorage.element( instanceIndex );
```

<a id="Constructor"></a>

## Constructor

### new StorageArrayElementNode( storageBufferNode : StorageBufferNode, indexNode : Node )

Constructs storage buffer element node.

**storageBufferNode**

The storage buffer node.

**indexNode**

The index node that defines the element access.

<a id="Properties"></a>

## Properties

<a id="isStorageArrayElementNode"></a>

### .isStorageArrayElementNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="storageBufferNode"></a>

### .storageBufferNode : StorageBufferNode

The storage buffer node.

<a id="Source"></a>

## Source

[src/nodes/utils/StorageArrayElementNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/StorageArrayElementNode.js)
