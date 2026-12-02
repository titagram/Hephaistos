> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/VarNode.html.md) · [API online](https://threejs.org/docs/pages/VarNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="VarNode"></a>

# VarNode

Class for representing shader variables as nodes. Variables are created from existing nodes like the following:

## Code Example

```js
const depth = sampleDepth( uvNode ).toVar( 'depth' );
```

<a id="Constructor"></a>

## Constructor

### new VarNode( node : Node, name : string, readOnly : boolean )

Constructs a new variable node.

**node**

The node for which a variable should be created.

**name**

The name of the variable in the shader.

Default is `null`.

**readOnly**

The read-only flag.

Default is `false`.

<a id="Properties"></a>

## Properties

<a id="assignable"></a>

### .assignable : boolean

Whether this node can be generated as an expression until it is assigned.

Default is `false`.

**Overrides:** [Node#assignable](Node.md#assignable)

<a id="global"></a>

### .global : boolean

`VarNode` sets this property to `true` by default.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="isVarNode"></a>

### .isVarNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the variable in the shader. If no name is defined, the node system auto-generates one.

Default is `null`.

**Overrides:** [Node#name](Node.md#name)

<a id="node"></a>

### .node : Node

The node for which a variable should be created.

<a id="parents"></a>

### .parents : boolean

Add this flag to the node system to indicate that this node require parents.

Default is `true`.

**Overrides:** [Node#parents](Node.md#parents)

<a id="readOnly"></a>

### .readOnly : boolean

The read-only flag.

Default is `false`.

<a id="Methods"></a>

## Methods

<a id="getAssignable"></a>

### .getAssignable() : boolean

Returns the assignable flag of this node.

**Returns:** The assignable flag.

<a id="setAssignable"></a>

### .setAssignable( value : boolean ) : VarNode

Sets the assignable flag for this node.

An assignable node is generated as an expression until it is assigned, at which point it is declared as a variable.

**value**

The value to set for the assignable flag.

**Returns:** This node.

<a id="Source"></a>

## Source

[src/nodes/core/VarNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/VarNode.js)
