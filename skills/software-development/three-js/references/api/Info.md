> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Info.html.md) · [API online](https://threejs.org/docs/pages/Info.html)

<a id="Info"></a>

# Info

This renderer module provides a series of statistical information about the GPU memory and the rendering process. Useful for debugging and monitoring.

<a id="Constructor"></a>

## Constructor

### new Info()

Constructs a new info component.

<a id="Properties"></a>

## Properties

<a id="autoReset"></a>

### .autoReset : boolean

Whether frame related metrics should automatically be resetted or not. This property should be set to `false` by apps which manage their own animation loop. They must then call `renderer.info.reset()` once per frame manually.

Default is `true`.

<a id="calls"></a>

### .calls : number (readonly)

The number of render calls since the app has been started.

Default is `0`.

<a id="compute"></a>

### .compute : Object (readonly)

Compute related metrics.

**calls**  
number

The number of compute calls since the app has been started.

**frameCalls**  
number

The number of compute calls of the current frame.

**timestamp**  
number

The timestamp of the frame when using `renderer.computeAsync()`.

<a id="frame"></a>

### .frame : number (readonly)

The current frame ID. This ID is managed by `NodeFrame`.

Default is `0`.

<a id="memory"></a>

### .memory : Object (readonly)

Memory related metrics.

**attributes**  
number

The number of active attributes.

**attributesSize**  
number

The memory size of active attributes in bytes.

**geometries**  
number

The number of active geometries.

**indexAttributes**  
number

The number of active index attributes.

**indexAttributesSize**  
number

The memory size of active index attributes in bytes.

**indirectStorageAttributes**  
number

The number of active indirect storage attributes.

**indirectStorageAttributesSize**  
number

The memory size of active indirect storage attributes in bytes.

**programs**  
number

The number of active programs.

**programsSize**  
number

The memory size of active programs in bytes.

**readbackBuffers**  
number

The number of active readback buffers.

**readbackBuffersSize**  
number

The memory size of active readback buffers in bytes.

**renderTargets**  
number

The number of active renderTargets.

**storageAttributes**  
number

The number of active storage attributes.

**storageAttributesSize**  
number

The memory size of active storage attributes in bytes.

**textures**  
number

The number of active textures.

**texturesSize**  
number

The memory size of active textures in bytes.

**uniformBuffers**  
number

The number of active uniform buffers.

**uniformBuffersSize**  
number

The memory size of active uniform buffers in bytes.

**total**  
number

The total memory size in bytes.

<a id="render"></a>

### .render : Object (readonly)

Render related metrics.

**calls**  
number

The number of render calls since the app has been started.

**frameCalls**  
number

The number of render calls of the current frame.

**drawCalls**  
number

The number of draw calls of the current frame.

**triangles**  
number

The number of rendered triangle primitives of the current frame.

**points**  
number

The number of rendered point primitives of the current frame.

**lines**  
number

The number of rendered line primitives of the current frame.

**timestamp**  
number

The timestamp of the frame.

<a id="Methods"></a>

## Methods

<a id="createAttribute"></a>

### .createAttribute( attribute : BufferAttribute )

Tracks a regular attribute memory explicitly.

**attribute**

The attribute to track.

<a id="createIndexAttribute"></a>

### .createIndexAttribute( attribute : BufferAttribute )

Tracks an index attribute memory explicitly.

**attribute**

The index attribute to track.

<a id="createIndirectStorageAttribute"></a>

### .createIndirectStorageAttribute( attribute : BufferAttribute )

Tracks an indirect storage attribute memory explicitly.

**attribute**

The indirect storage attribute to track.

<a id="createProgram"></a>

### .createProgram( program : ProgrammableStage )

Tracks program memory explicitly, updating counts and byte tracking.

**program**

The program to track.

<a id="createReadbackBuffer"></a>

### .createReadbackBuffer( readbackBuffer : ReadbackBuffer )

Tracks a readback buffer memory explicitly.

**readbackBuffer**

The readback buffer to track.

<a id="createStorageAttribute"></a>

### .createStorageAttribute( attribute : BufferAttribute )

Tracks a storage attribute memory explicitly.

**attribute**

The storage attribute to track.

<a id="createTexture"></a>

### .createTexture( texture : Texture )

Tracks texture memory explicitly, updating counts and byte tracking.

**texture**

<a id="createUniformBuffer"></a>

### .createUniformBuffer( uniformBuffer : UniformBuffer )

Tracks a uniform buffer memory explicitly.

**uniformBuffer**

The uniform buffer to track.

<a id="destroyAttribute"></a>

### .destroyAttribute( attribute : BufferAttribute )

Tracks attribute memory explicitly, updating counts and byte tracking.

**attribute**

<a id="destroyProgram"></a>

### .destroyProgram( program : Object )

Tracks program memory explicitly, updating counts and byte tracking.

**program**

The program to track.

<a id="destroyReadbackBuffer"></a>

### .destroyReadbackBuffer( readbackBuffer : ReadbackBuffer )

Tracks a readback buffer memory explicitly.

**readbackBuffer**

The readback buffer to track.

<a id="destroyTexture"></a>

### .destroyTexture( texture : Texture )

Tracks texture memory explicitly, updating counts and byte tracking.

**texture**

<a id="destroyUniformBuffer"></a>

### .destroyUniformBuffer( uniformBuffer : UniformBuffer )

Tracks a uniform buffer memory explicitly.

**uniformBuffer**

The uniform buffer to track.

### .dispose()

Performs a complete reset of the object.

### .reset()

Resets frame related metrics.

<a id="update"></a>

### .update( object : Object3D, count : number, instanceCount : number )

This method should be executed per draw call and updates the corresponding metrics.

**object**

The 3D object that is going to be rendered.

**count**

The vertex or index count.

**instanceCount**

The instance count.

<a id="Source"></a>

## Source

[src/renderers/common/Info.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/Info.js)
