> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Earcut.html.md) · [API online](https://threejs.org/docs/pages/Earcut.html)

<a id="Earcut"></a>

# Earcut

An implementation of the earcut polygon triangulation algorithm. The code is a port of [mapbox/earcut](https://github.com/mapbox/earcut).

<a id="Constructor"></a>

## Constructor

### new Earcut()

See:

*   [https://github.com/mapbox/earcut](https://github.com/mapbox/earcut)

## Static Methods

<a id="triangulate"></a>

### .triangulate( data : Array.<number>, holeIndices : Array.<number>, dim : number ) : Array.<number>

Triangulates the given shape definition by returning an array of triangles.

**data**

An array with 2D points.

**holeIndices**

An array with indices defining holes.

**dim**

The number of coordinates per vertex in the input array.

Default is `2`.

**Returns:** An array representing the triangulated faces. Each face is defined by three consecutive numbers representing vertex indices.

<a id="Source"></a>

## Source

[src/extras/Earcut.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/Earcut.js)
