> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PropertyNode.html.md) · [API online](https://threejs.org/docs/pages/PropertyNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="PropertyNode"></a>

# PropertyNode

This class represents a shader property. It can be used to explicitly define a property and assign a value to it.

`PropertyNode` is used by the engine to predefined common material properties for TSL code.

## Code Example

```js
const threshold = property( 'float', 'threshold' ).assign( THRESHOLD );
```

<a id="Constructor"></a>

## Constructor

### new PropertyNode( nodeType : string, name : string, varying : boolean, placeholderNode : Node )

Constructs a new property node.

**nodeType**

The type of the node.

**name**

The name of the property in the shader.

Default is `null`.

**varying**

Whether this property is a varying or not.

Default is `false`.

**placeholderNode**

The placeholder node if not assigned.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="global"></a>

### .global : boolean

This flag is used for global cache.

Default is `true`.

**Overrides:** [Node#global](Node.md#global)

<a id="isPropertyNode"></a>

### .isPropertyNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="name"></a>

### .name : string

The name of the property in the shader. If no name is defined, the node system auto-generates one.

Default is `null`.

**Overrides:** [Node#name](Node.md#name)

<a id="placeholderNode"></a>

### .placeholderNode : Node

The placeholder node of the property if it is not assigned.

Default is `null`.

<a id="varying"></a>

### .varying : boolean

Whether this property is a varying or not.

Default is `false`.

<a id="Source"></a>

## Source

[src/nodes/core/PropertyNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/PropertyNode.js)
