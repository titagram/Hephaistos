> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/UserDataNode.html.md) · [API online](https://threejs.org/docs/pages/UserDataNode.html)

*Inheritance: EventDispatcher → Node → ReferenceNode →*

<a id="UserDataNode"></a>

# UserDataNode

A special type of reference node that allows to link values in `userData` fields to node objects.

Since `UserDataNode` is extended from [ReferenceNode](ReferenceNode.md), the node value will automatically be updated when the `rotation` user data field changes.

## Code Example

```js
sprite.userData.rotation = 1; // stores individual rotation per sprite
const material = new THREE.SpriteNodeMaterial();
material.rotationNode = userData( 'rotation', 'float' );
```

<a id="Constructor"></a>

## Constructor

### new UserDataNode( property : string, inputType : string, userData : Object )

Constructs a new user data node.

**property**

The property name that should be referenced by the node.

**inputType**

The node data type of the reference.

**userData**

A reference to the `userData` object. If not provided, the `userData` property of the 3D object that uses the node material is evaluated.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="userData"></a>

### .userData : Object

A reference to the `userData` object. If not provided, the `userData` property of the 3D object that uses the node material is evaluated.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="updateReference"></a>

### .updateReference( state : NodeFrame | NodeBuilder ) : Object

Overwritten to make sure [ReferenceNode#reference](ReferenceNode.md#reference) points to the correct `userData` field.

**state**

The current state to evaluate.

**Overrides:** [ReferenceNode#updateReference](ReferenceNode.md#updateReference)

**Returns:** A reference to the `userData` field.

<a id="Source"></a>

## Source

[src/nodes/accessors/UserDataNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/UserDataNode.js)
