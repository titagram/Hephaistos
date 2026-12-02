> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StackNode.html.md) · [API online](https://threejs.org/docs/pages/StackNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="StackNode"></a>

# StackNode

Stack is a helper for Nodes that need to produce stack-based code instead of continuous flow. They are usually needed in cases like `If`, `Else`.

<a id="Constructor"></a>

## Constructor

### new StackNode( parent : StackNode )

Constructs a new stack node.

**parent**

The parent stack node.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isStackNode"></a>

### .isStackNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="nodes"></a>

### .nodes : Array.<Node>

List of nodes.

<a id="outputNode"></a>

### .outputNode : Node

The output node.

Default is `null`.

<a id="parent"></a>

### .parent : StackNode

The parent stack node.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="Case"></a>

### .Case( …params : any ) : StackNode

Represents a `case` statement in TSL. The TSL version accepts an arbitrary numbers of values. The last parameter must be the callback method that should be executed in the `true` case.

**params**

The values of the `Case()` statement as well as the callback method.

**Returns:** A reference to this stack node.

<a id="Default"></a>

### .Default( method : function ) : StackNode

Represents the default code block of a Switch/Case statement.

**method**

TSL code which is executed in the `else` case.

**Returns:** A reference to this stack node.

<a id="Else"></a>

### .Else( method : function ) : StackNode

Represent an `else` statement in TSL.

**method**

TSL code which is executed in the `else` case.

**Returns:** A reference to this stack node.

<a id="ElseIf"></a>

### .ElseIf( boolNode : Node, method : function ) : StackNode

Represent an `elseif` statement in TSL.

**boolNode**

Represents the condition.

**method**

TSL code which is executed if the condition evaluates to `true`.

**Returns:** A reference to this stack node.

<a id="If"></a>

### .If( boolNode : Node, method : function ) : StackNode

Represent an `if` statement in TSL.

**boolNode**

Represents the condition.

**method**

TSL code which is executed if the condition evaluates to `true`.

**Returns:** A reference to this stack node.

<a id="Switch"></a>

### .Switch( expression : any ) : StackNode

Represents a `switch` statement in TSL.

**expression**

Represents the expression.

**Returns:** A reference to this stack node.

<a id="addToStack"></a>

### .addToStack( node : Node, index : number ) : StackNode

Adds a node to this stack.

**node**

The node to add.

**index**

The index of the node. If not specified, the node will be added to the end of the stack.

Default is `-1`.

**Returns:** A reference to this stack node.

<a id="addToStackBefore"></a>

### .addToStackBefore( node : Node, beforeNode : Node ) : StackNode

Adds a node to the stack before the given node, by default the current node.

**node**

The node to add.

**beforeNode**

The node of the stack that the node is added before.

Default is `this._currentNode`.

**Returns:** A reference to this stack node.

<a id="Source"></a>

## Source

[src/nodes/core/StackNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/StackNode.js)
