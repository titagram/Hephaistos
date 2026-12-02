> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TrashcanGenerator.html.md) · [API online](https://threejs.org/docs/pages/TrashcanGenerator.html)

<a id="TrashcanGenerator"></a>

# TrashcanGenerator

The NYC green wire-mesh litter basket: a slightly tapered drum with a heavy top rim, a foot ring and a dark bag of trash inside. Built once and instanced across a list of placements; one cheap material branches on a baked `partId`, drawing the mesh weave procedurally from the drum's own UVs so no alpha or extra geometry is needed. Canonical model stands on `y = 0`, centred in X / Z.

## Code Example

```js
const cans = new TrashcanGenerator();
scene.add( cans.build( placements ) ); // placements: Matrix4[]
```

<a id="Constructor"></a>

## Constructor

### new TrashcanGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/city/TrashcanGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/city/TrashcanGenerator.js)
