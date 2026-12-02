> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WebGPUTimestampQueryPool.html.md) · [API online](https://threejs.org/docs/pages/WebGPUTimestampQueryPool.html)

*Inheritance: TimestampQueryPool →*

<a id="WebGPUTimestampQueryPool"></a>

# WebGPUTimestampQueryPool

Manages a pool of WebGPU timestamp queries for performance measurement. Extends the base TimestampQueryPool to provide WebGPU-specific implementation.

<a id="Constructor"></a>

## Constructor

### new WebGPUTimestampQueryPool( device : GPUDevice, type : string, maxQueries : number )

Creates a new WebGPU timestamp query pool.

**device**

The WebGPU device to create queries on.

**type**

The type identifier for this query pool.

**maxQueries**

Maximum number of queries this pool can hold.

Default is `2048`.

<a id="Methods"></a>

## Methods

<a id="allocateQueriesForContext"></a>

### .allocateQueriesForContext( uid : string ) : number

Allocates a pair of queries for a given render context.

**uid**

A unique identifier for the render context.

**Overrides:** [TimestampQueryPool#allocateQueriesForContext](TimestampQueryPool.md#allocateQueriesForContext)

**Returns:** The base offset for the allocated queries, or null if allocation failed.

<a id="dispose"></a>

### .dispose() : Promise (async)

Dispose of the query pool.

**Overrides:** [TimestampQueryPool#dispose](TimestampQueryPool.md#dispose)

**Returns:** A Promise that resolves when the dispose has been executed.

<a id="resolveQueriesAsync"></a>

### .resolveQueriesAsync() : Promise.<number> (async)

Asynchronously resolves all pending queries and returns the total duration. If there's already a pending resolve operation, returns that promise instead.

**Overrides:** [TimestampQueryPool#resolveQueriesAsync](TimestampQueryPool.md#resolveQueriesAsync)

**Returns:** The total duration in milliseconds, or the last valid value if resolution fails.

<a id="Source"></a>

## Source

[src/renderers/webgpu/utils/WebGPUTimestampQueryPool.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/webgpu/utils/WebGPUTimestampQueryPool.js)
