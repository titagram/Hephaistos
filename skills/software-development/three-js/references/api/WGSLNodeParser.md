> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WGSLNodeParser.html.md) · [API online](https://threejs.org/docs/pages/WGSLNodeParser.html)

*Inheritance: NodeParser →*

<a id="WGSLNodeParser"></a>

# WGSLNodeParser

A WGSL node parser.

<a id="Constructor"></a>

## Constructor

### new WGSLNodeParser()

<a id="Methods"></a>

## Methods

<a id="parseFunction"></a>

### .parseFunction( source : string ) : WGSLNodeFunction

The method parses the given WGSL code an returns a node function.

**source**

The WGSL code.

**Overrides:** [NodeParser#parseFunction](NodeParser.md#parseFunction)

**Returns:** A node function.

<a id="Source"></a>

## Source

[src/renderers/webgpu/nodes/WGSLNodeParser.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/webgpu/nodes/WGSLNodeParser.js)
