> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ReadbackBuffer.html.md) · [API online](https://threejs.org/docs/pages/ReadbackBuffer.html)

*Inheritance: EventDispatcher →*

<a id="ReadbackBuffer"></a>

# ReadbackBuffer

A readback buffer is used to transfer data from the GPU to the CPU. It is primarily used to read back compute shader results.

<a id="Constructor"></a>

## Constructor

### new ReadbackBuffer( maxByteLength : number )

Constructs a new readback buffer.

**maxByteLength**

The maximum size of the buffer to be read back.

<a id="Properties"></a>

## Properties

<a id="buffer"></a>

### .buffer : ArrayBuffer | null

The mapped, read back array buffer.

<a id="isReadbackBuffer"></a>

### .isReadbackBuffer : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="maxByteLength"></a>

### .maxByteLength : number

The maximum size of the buffer to be read back.

<a id="name"></a>

### .name : string

Name used for debugging purposes.

<a id="Methods"></a>

## Methods

### .dispose()

Frees internal resources.

### .release()

Releases the mapped buffer data so the GPU buffer can be used by the GPU again.

Note: Any `ArrayBuffer` data associated with this readback buffer are removed and no longer accessible after calling this method.

<a id="Source"></a>

## Source

[src/renderers/common/ReadbackBuffer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/ReadbackBuffer.js)
