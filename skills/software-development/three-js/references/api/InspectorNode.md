> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/InspectorNode.html.md) · [API online](https://threejs.org/docs/pages/InspectorNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="InspectorNode"></a>

# InspectorNode

InspectorNode is a wrapper node that allows inspection of node values during rendering. It can be used to debug or analyze node outputs in the rendering pipeline.

The inspector node is registered by the inspected node when it is built, see Node#\_setupInspector.

<a id="Constructor"></a>

## Constructor

### new InspectorNode( node : Node, name : string, callback : function | null )

Creates an InspectorNode.

**node**

The node to inspect.

**name**

Optional name for the inspector node.

Default is `''`.

**callback**

Optional callback to modify the node presented by the inspector.

Default is `null`.

## Static Properties

### .type

Returns the type of the node.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Returns the type of the wrapped node.

**builder**

The node builder.

**Overrides:** [Node#generateNodeType](Node.md#generateNodeType)

<a id="getName"></a>

### .getName() : string

Returns the name of the inspector node.

<a id="update"></a>

### .update( frame : NodeFrame )

Updates the inspector node, allowing inspection of the wrapped node.

**frame**

A reference to the current node frame.

**Overrides:** [Node#update](Node.md#update)

<a id="Source"></a>

## Source

[src/nodes/core/InspectorNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/InspectorNode.js)
