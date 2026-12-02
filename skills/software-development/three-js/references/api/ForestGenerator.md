> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ForestGenerator.html.md) · [API online](https://threejs.org/docs/pages/ForestGenerator.html)

<a id="ForestGenerator"></a>

# ForestGenerator

Carpets a [TerrainGenerator](TerrainGenerator.md) with trees in a single instanced draw call. Each tree is a distorted icosphere with a baked crown gradient. Altitude, slope and a density mask control placement; rotation and scale vary between trees.

Compatible terrain objects expose `sampleHeight`, `sampleSlope`, `minY`, `maxY` and `parameters.size`.

## Code Example

```js
const forest = new ForestGenerator( { count: 500000 } );
scene.add( forest.build( terrain ) );
```

<a id="Constructor"></a>

## Constructor

### new ForestGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/ForestGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/ForestGenerator.js)
