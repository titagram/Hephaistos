> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CodeNode.html.md) · [API online](https://threejs.org/docs/pages/CodeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="CodeNode"></a>

# CodeNode

This class represents native code sections. It is the base class for modules like [FunctionNode](FunctionNode.md) which allows to implement functions with native shader languages.

<a id="Constructor"></a>

## Constructor

### new CodeNode( code : string, includes : Array.<Node>, language : 'js' | 'wgsl' | 'glsl' )

Constructs a new code node.

**code**

The native code.

Default is `''`.

**includes**

An array of includes.

Default is `[]`.

**language**

The used language.

Default is `''`.

<a id="Properties"></a>

## Properties

<a id="code"></a>

### .code : string

The native code.

Default is `''`.

<a id="global"></a>

### .global : boolean

This flag is used for global cache.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="includes"></a>

### .includes : Array.<Node>

An array of includes

Default is `[]`.

<a id="isCodeNode"></a>

### .isCodeNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="language"></a>

### .language : 'js' | 'wgsl' | 'glsl'

The used language.

Default is `''`.

<a id="Methods"></a>

## Methods

<a id="getIncludes"></a>

### .getIncludes( builder : NodeBuilder ) : Array.<Node>

Returns the includes of this code node.

**builder**

The current node builder.

**Returns:** The includes.

<a id="setIncludes"></a>

### .setIncludes( includes : Array.<Node> ) : CodeNode

Sets the includes of this code node.

**includes**

The includes to set.

**Returns:** A reference to this node.

<a id="Source"></a>

## Source

[src/nodes/code/CodeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/code/CodeNode.js)
