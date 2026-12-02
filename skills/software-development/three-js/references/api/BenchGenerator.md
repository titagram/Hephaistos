> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/BenchGenerator.html.md) · [API online](https://threejs.org/docs/pages/BenchGenerator.html)

<a id="BenchGenerator"></a>

# BenchGenerator

A public street bench: timber slats carried on two cast-iron end frames that curl into armrests, with a reclined slatted backrest. Built once and instanced across a list of placements, dressed with one cheap material that branches on a baked `partId` ( warm stained wood, dark iron ).

The canonical model stands on `y = 0`, centred in X / Z, runs along X and seats toward `+Z`, so a placement whose local `+Z` faces the road sits a passer-by looking out over it.

## Code Example

```js
const benches = new BenchGenerator();
scene.add( benches.build( placements ) ); // placements: Matrix4[]
```

<a id="Constructor"></a>

## Constructor

### new BenchGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/city/BenchGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/city/BenchGenerator.js)
