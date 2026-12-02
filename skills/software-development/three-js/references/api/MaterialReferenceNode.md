> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaterialReferenceNode.html.md) · [API online](https://threejs.org/docs/pages/MaterialReferenceNode.html)

*Inheritance: EventDispatcher → Node → ReferenceNode →*

<a id="MaterialReferenceNode"></a>

# MaterialReferenceNode

This node is a special type of reference node which is intended for linking material properties with node values.

When changing `material.opacity`, the node value of `opacityNode` will automatically be updated.

## Code Example

```js
const opacityNode = materialReference( 'opacity', 'float', material );
```

<a id="Constructor"></a>

## Constructor

### new MaterialReferenceNode( property : string, inputType : string, material : Material )

Constructs a new material reference node.

**property**

The name of the property the node refers to.

**inputType**

The uniform type that should be used to represent the property value.

**material**

The material the property belongs to. When no material is set, the node refers to the material of the current rendered object.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isMaterialReferenceNode"></a>

### .isMaterialReferenceNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="material"></a>

### .material : Material

The material the property belongs to. When no material is set, the node refers to the material of the current rendered object.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="updateReference"></a>

### .updateReference( state : NodeFrame | NodeBuilder ) : Object

Updates the reference based on the given state. The state is only evaluated [MaterialReferenceNode#material](#material) is not set.

**state**

The current state.

**Overrides:** [ReferenceNode#updateReference](ReferenceNode.md#updateReference)

**Returns:** The updated reference.

<a id="Source"></a>

## Source

[src/nodes/accessors/MaterialReferenceNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/MaterialReferenceNode.js)
