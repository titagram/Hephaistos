> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeCache.html.md) · [API online](https://threejs.org/docs/pages/NodeCache.html)

<a id="NodeCache"></a>

# NodeCache

This utility class is used in [NodeBuilder](NodeBuilder.md) as an internal cache data structure for node data.

<a id="Constructor"></a>

## Constructor

### new NodeCache( parent : NodeCache )

Constructs a new node cache.

**parent**

A reference to a parent cache.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="id"></a>

### .id : number (readonly)

The id of the cache.

<a id="nodesData"></a>

### .nodesData : WeakMap.<Node, Object>

A weak map for managing node data.

<a id="parent"></a>

### .parent : NodeCache

Reference to a parent node cache.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="getData"></a>

### .getData( node : Node ) : Object

Returns the data for the given node.

**node**

The node.

**Returns:** The data for the node.

<a id="setData"></a>

### .setData( node : Node, data : Object )

Sets the data for a given node.

**node**

The node.

**data**

The data that should be cached.

<a id="Source"></a>

## Source

[src/nodes/core/NodeCache.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeCache.js)
