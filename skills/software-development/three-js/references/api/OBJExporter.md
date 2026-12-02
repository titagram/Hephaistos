> Three.js r187 · Addons / Exporters · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/OBJExporter.html.md) · [API online](https://threejs.org/docs/pages/OBJExporter.html)

<a id="OBJExporter"></a>

# OBJExporter

An exporter for OBJ.

`OBJExporter` is not able to export material data into MTL files so only geometry data are supported.

## Code Example

```js
const exporter = new OBJExporter();
const data = exporter.parse( scene );
```

<a id="Import"></a>

## Import

OBJExporter is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { OBJExporter } from 'three/addons/exporters/OBJExporter.js';
```

<a id="Constructor"></a>

## Constructor

### new OBJExporter()

<a id="Methods"></a>

## Methods

<a id="parse"></a>

### .parse( object : Object3D ) : string

Parses the given 3D object and generates the OBJ output.

If the 3D object is composed of multiple children and geometry, they are merged into a single mesh in the file.

**object**

The 3D object to export.

**Returns:** The exported OBJ.

<a id="Source"></a>

## Source

[examples/jsm/exporters/OBJExporter.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/exporters/OBJExporter.js)
