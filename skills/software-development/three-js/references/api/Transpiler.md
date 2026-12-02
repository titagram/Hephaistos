> Three.js r187 · Addons / Transpiler · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Transpiler.html.md) · [API online](https://threejs.org/docs/pages/Transpiler.html)

<a id="Transpiler"></a>

# Transpiler

A class that transpiles shader code from one language into another.

`Transpiler` can only be used to convert GLSL into TSL right now. It is intended to support developers when they want to migrate their custom materials from the current to the new node-based material system.

<a id="Import"></a>

## Import

Transpiler is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import Transpiler from 'three/addons/transpiler/Transpiler.js';
```

<a id="Constructor"></a>

## Constructor

### new Transpiler( decoder : GLSLDecoder, encoder : TSLEncoder )

Constructs a new transpiler.

**decoder**

The GLSL decoder.

**encoder**

The TSL encoder.

<a id="Properties"></a>

## Properties

<a id="decoder"></a>

### .decoder : GLSLDecoder

The GLSL decoder. This component parse GLSL and produces a language-independent AST for further processing.

<a id="encoder"></a>

### .encoder : TSLEncoder

The TSL encoder. It takes the AST and emits TSL code.

<a id="linker"></a>

### .linker : Linker

The linker. It processes the AST and resolves variable and function references, ensuring that all dependencies are properly linked.

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( source : string ) : string

Parses the given GLSL source and returns TSL syntax.

**source**

The GLSL source.

**Returns:** The TSL code.

<a id="Source"></a>

## Source

[examples/jsm/transpiler/Transpiler.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/transpiler/Transpiler.js)
