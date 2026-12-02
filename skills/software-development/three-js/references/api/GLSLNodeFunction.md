> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GLSLNodeFunction.html.md) · [API online](https://threejs.org/docs/pages/GLSLNodeFunction.html)

*Inheritance: NodeFunction →*

<a id="GLSLNodeFunction"></a>

# GLSLNodeFunction

This class represents a GLSL node function.

<a id="Constructor"></a>

## Constructor

### new GLSLNodeFunction( source : string )

Constructs a new GLSL node function.

**source**

The GLSL source.

<a id="Methods"></a>

## Methods

<a id="getCode"></a>

### .getCode( name : string ) : string

This method returns the GLSL code of the node function.

**name**

The function's name.

Default is `this.name`.

**Overrides:** [NodeFunction#getCode](NodeFunction.md#getCode)

**Returns:** The shader code.

<a id="Source"></a>

## Source

[src/nodes/parsers/GLSLNodeFunction.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/parsers/GLSLNodeFunction.js)
