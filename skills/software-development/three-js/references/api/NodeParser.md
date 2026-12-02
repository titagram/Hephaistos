> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/NodeParser.html.md) · [API online](https://threejs.org/docs/pages/NodeParser.html)

<a id="NodeParser"></a>

# NodeParser

Base class for node parsers. A derived parser must be implemented for each supported native shader language.

<a id="Constructor"></a>

## Constructor

### new NodeParser()

<a id="Methods"></a>

## Methods

<a id="parseFunction"></a>

### .parseFunction( source : string ) : NodeFunction (abstract)

The method parses the given native code an returns a node function.

**source**

The native shader code.

**Returns:** A node function.

<a id="Source"></a>

## Source

[src/nodes/core/NodeParser.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/NodeParser.js)
