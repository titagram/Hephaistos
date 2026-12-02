> Three.js r187 · Addons / Exporters · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/STLExporter.html.md) · [API online](https://threejs.org/docs/pages/STLExporter.html)

<a id="STLExporter"></a>

# STLExporter

An exporter for STL.

STL files describe only the surface geometry of a three-dimensional object without any representation of color, texture or other common model attributes. The STL format specifies both ASCII and binary representations, with binary being more compact. STL files contain no scale information or indexes, and the units are arbitrary.

## Code Example

```js
const exporter = new STLExporter();
const data = exporter.parse( mesh, { binary: true } );
```

<a id="Import"></a>

## Import

STLExporter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { STLExporter } from 'three/addons/exporters/STLExporter.js';
```

<a id="Constructor"></a>

## Constructor

### new STLExporter()

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( scene : Object3D, options : STLExporter~Options ) : string | ArrayBuffer

Parses the given 3D object and generates the STL output.

If the 3D object is composed of multiple children and geometry, they are merged into a single mesh in the file.

**scene**

A scene, mesh or any other 3D object containing meshes to encode.

**options**

The export options.

**Returns:** The exported STL.

## Type Definitions

<a id="Options"></a>

### .Options

Export options of `STLExporter`.

**binary**  
boolean

Whether to export in binary format or ASCII.

Default is `false`.

<a id="Source"></a>

## Source

[examples/jsm/exporters/STLExporter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/exporters/STLExporter.js)
