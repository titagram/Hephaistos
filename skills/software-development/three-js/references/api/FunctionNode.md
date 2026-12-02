> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/FunctionNode.html.md) · [API online](https://threejs.org/docs/pages/FunctionNode.html)

*Inheritance: EventDispatcher → Node → CodeNode →*

<a id="FunctionNode"></a>

# FunctionNode

This class represents a native shader function. It can be used to implement certain aspects of a node material with native shader code. There are two predefined TSL functions for easier usage.

*   `wgslFn`: Creates a WGSL function node.
*   `glslFn`: Creates a GLSL function node.

A basic example with one include looks like so:

## Code Example

```js
const desaturateWGSLFn = wgslFn( `
	fn desaturate( color:vec3<f32> ) -> vec3<f32> {
		let lum = vec3<f32>( 0.299, 0.587, 0.114 );
		return vec3<f32>( dot( lum, color ) );
	}`
);
const someWGSLFn = wgslFn( `
	fn someFn( color:vec3<f32> ) -> vec3<f32> {
		return desaturate( color );
	}
`, [ desaturateWGSLFn ] );
material.colorNode = someWGSLFn( { color: texture( map ) } );
```

<a id="Constructor"></a>

## Constructor

### new FunctionNode( code : string, includes : Array.<Node>, language : 'js' | 'wgsl' | 'glsl' )

Constructs a new function node.

**code**

The native code.

Default is `''`.

**includes**

An array of includes.

Default is `[]`.

**language**

The used language.

Default is `''`.

<a id="Methods"></a>

## Methods

<a id="generateNodeType"></a>

### .generateNodeType( builder : NodeBuilder ) : string

Returns the type of this function node.

**builder**

The current node builder.

**Overrides:** [CodeNode#generateNodeType](https://threejs.org/docs/pages/CodeNode.html#generateNodeType)

**Returns:** The type.

<a id="getInputs"></a>

### .getInputs( builder : NodeBuilder ) : Array.<NodeFunctionInput>

Returns the inputs of this function node.

**builder**

The current node builder.

**Returns:** The inputs.

<a id="getMemberType"></a>

### .getMemberType( builder : NodeBuilder, name : string ) : string

Returns the type of a member of this function node.

**builder**

The current node builder.

**name**

The name of the member.

**Overrides:** [CodeNode#getMemberType](https://threejs.org/docs/pages/CodeNode.html#getMemberType)

**Returns:** The type of the member.

<a id="getNodeFunction"></a>

### .getNodeFunction( builder : NodeBuilder ) : NodeFunction

Returns the node function for this function node.

**builder**

The current node builder.

**Returns:** The node function.

<a id="Source"></a>

## Source

[src/nodes/code/FunctionNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/code/FunctionNode.js)
