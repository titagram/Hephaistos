> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/GLSLNodeParser.html.md) · [API online](https://threejs.org/docs/pages/GLSLNodeParser.html)

*Inheritance: NodeParser →*

<a id="GLSLNodeParser"></a>

# GLSLNodeParser

A GLSL node parser.

<a id="Constructor"></a>

## Constructor

### new GLSLNodeParser()

<a id="Methods"></a>

## Methods

<a id="parseFunction"></a>

### .parseFunction( source : string ) : GLSLNodeFunction

The method parses the given GLSL code an returns a node function.

**source**

The GLSL code.

**Overrides:** [NodeParser#parseFunction](NodeParser.md#parseFunction)

**Returns:** A node function.

<a id="Source"></a>

## Source

[src/nodes/parsers/GLSLNodeParser.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/parsers/GLSLNodeParser.js)
