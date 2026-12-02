> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TimestampQueryPool.html.md) · [API online](https://threejs.org/docs/pages/TimestampQueryPool.html)

<a id="TimestampQueryPool"></a>

# TimestampQueryPool

Abstract base class of a timestamp query pool.

<a id="Constructor"></a>

## Constructor

### new TimestampQueryPool( maxQueries : number ) (abstract)

Creates a new timestamp query pool.

**maxQueries**

Maximum number of queries this pool can hold.

Default is `256`.

<a id="Properties"></a>

## Properties

<a id="currentQueryIndex"></a>

### .currentQueryIndex : number

How many queries allocated so far.

Default is `0`.

<a id="frames"></a>

### .frames : Array.<number>

Stores all timestamp frames.

<a id="isDisposed"></a>

### .isDisposed : boolean

Whether the pool has been disposed or not.

Default is `false`.

<a id="lastValue"></a>

### .lastValue : number

The total frame duration until the next update.

Default is `0`.

<a id="maxQueries"></a>

### .maxQueries : number

Maximum number of queries this pool can hold.

Default is `256`.

<a id="pendingResolve"></a>

### .pendingResolve : boolean | Promise.<number>

This property is used to avoid multiple concurrent resolve operations. The WebGL backend uses it as a boolean flag. In context of WebGPU, it holds the promise of the current resolve operation.

Default is `false`.

<a id="queryOffsets"></a>

### .queryOffsets : Map.<string, number>

Tracks offsets for different contexts.

<a id="timestamps"></a>

### .timestamps : Map.<string, number>

Stores the latest timestamp for each render context.

<a id="trackTimestamp"></a>

### .trackTimestamp : boolean

Whether to track timestamps or not.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="allocateQueriesForContext"></a>

### .allocateQueriesForContext( uid : string, frameId : number ) : number (abstract)

Allocate queries for a specific uid.

**uid**

A unique identifier for the render context.

**frameId**

The current frame identifier.

<a id="dispose"></a>

### .dispose() (abstract)

Dispose of the query pool.

<a id="getTimestamp"></a>

### .getTimestamp( uid : string ) : number

Returns the timestamp for a given render context.

**uid**

A unique identifier for the render context.

**Returns:** The timestamp, or undefined if not available.

<a id="getTimestampFrames"></a>

### .getTimestampFrames() : Array.<number>

Returns all timestamp frames.

**Returns:** The timestamp frames.

<a id="hasTimestampQuery"></a>

### .hasTimestampQuery( uid : string ) : boolean

Returns whether a timestamp is available for a given render context.

**uid**

A unique identifier for the render context.

**Returns:** True if a timestamp is available, false otherwise.

<a id="resolveQueriesAsync"></a>

### .resolveQueriesAsync() : Promise.<number> | number (async, abstract)

Resolve all timestamps and return data (or process them).

**Returns:** The resolved timestamp value.

<a id="Source"></a>

## Source

[src/renderers/common/TimestampQueryPool.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/common/TimestampQueryPool.js)
