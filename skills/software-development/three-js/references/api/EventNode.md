> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/EventNode.html.md) · [API online](https://threejs.org/docs/pages/EventNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="EventNode"></a>

# EventNode

EventNode is a node that executes a callback during specific update phases.

<a id="Constructor"></a>

## Constructor

### new EventNode( eventType : string, callback : function )

Creates an EventNode.

**eventType**

The type of event

**callback**

The callback to execute on update.

<a id="Source"></a>

## Source

[src/nodes/utils/EventNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/utils/EventNode.js)
