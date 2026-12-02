> Three.js r187 · Addons / Utils · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WorkerPool.html.md) · [API online](https://threejs.org/docs/pages/WorkerPool.html)

<a id="WorkerPool"></a>

# WorkerPool

A simple pool for managing Web Workers.

<a id="Import"></a>

## Import

WorkerPool is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { WorkerPool } from 'three/addons/utils/WorkerPool.js';
```

<a id="Constructor"></a>

## Constructor

### new WorkerPool( pool : number )

Constructs a new Worker pool.

**pool**

The size of the pool.

Default is `4`.

<a id="Classes"></a>

## Classes

[WorkerPool](WorkerPool.md)

<a id="Properties"></a>

## Properties

<a id="pool"></a>

### .pool : number

The size of the pool.

Default is `4`.

<a id="queue"></a>

### .queue : Array.<Object>

A message queue.

<a id="workerCreator"></a>

### .workerCreator : function

A factory function for creating workers.

<a id="workerStatus"></a>

### .workerStatus : number

The current worker status.

<a id="workers"></a>

### .workers : Array.<Worker>

An array of Workers.

<a id="workersResolve"></a>

### .workersResolve : Array.<function()>

An array with resolve functions for messages.

<a id="Methods"></a>

## Methods

### .dispose()

Terminates all Workers of this pool. Call this method whenever this Worker pool is no longer used in your app.

<a id="postMessage"></a>

### .postMessage( msg : Object, transfer : Array.<ArrayBuffer> ) : Promise

Post a message to an idle Worker. If no Worker is available, the message is pushed into a message queue for later processing.

**msg**

The message.

**transfer**

An array with array buffers for data transfer.

**Returns:** A Promise that resolves when the message has been processed.

<a id="setWorkerCreator"></a>

### .setWorkerCreator( workerCreator : function )

Sets a function that is responsible for creating Workers.

**workerCreator**

The worker creator function.

<a id="setWorkerLimit"></a>

### .setWorkerLimit( pool : number )

Sets the Worker limit

**pool**

The size of the pool.

<a id="Source"></a>

## Source

[examples/jsm/utils/WorkerPool.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/utils/WorkerPool.js)
