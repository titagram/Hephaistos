> Three.js r187 · Core / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/WGSLNodeFunction.html.md) · [API online](https://threejs.org/docs/pages/WGSLNodeFunction.html)

*Inheritance: NodeFunction →*

<a id="WGSLNodeFunction"></a>

# WGSLNodeFunction

This class represents a WSL node function.

<a id="Constructor"></a>

## Constructor

### new WGSLNodeFunction( source : string )

Constructs a new WGSL node function.

**source**

The WGSL source.

<a id="Methods"></a>

## Methods

<a id="getCode"></a>

### .getCode( name : string ) : string

This method returns the WGSL code of the node function.

**name**

The function's name.

Default is `this.name`.

**Overrides:** [NodeFunction#getCode](NodeFunction.md#getCode)

**Returns:** The shader code.

<a id="Source"></a>

## Source

[src/renderers/webgpu/nodes/WGSLNodeFunction.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/renderers/webgpu/nodes/WGSLNodeFunction.js)
