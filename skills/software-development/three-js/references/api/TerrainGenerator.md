> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TerrainGenerator.html.md) · [API online](https://threejs.org/docs/pages/TerrainGenerator.html)

<a id="TerrainGenerator"></a>

# TerrainGenerator

Bakes a procedural mountain range into a single mesh, returned in a `THREE.Group`. Domain-warped, derivative-damped noise shapes the ridges; thermal erosion relaxes steep slopes. A TSL material shades grass, rock and snow from altitude and slope.

The baked grid is available through TerrainGenerator#sampleHeight for placing a forest or other objects on the terrain.

## Code Example

```js
const terrain = new TerrainGenerator( { seed: 1 } );
scene.add( terrain.build() );
```

<a id="Constructor"></a>

## Constructor

### new TerrainGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/TerrainGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/TerrainGenerator.js)
