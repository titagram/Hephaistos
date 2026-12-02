> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/CarGenerator.html.md) · [API online](https://threejs.org/docs/pages/CarGenerator.html)

<a id="CarGenerator"></a>

# CarGenerator

A low-poly car fleet with lofted bodies, circular wheel arches, curved windscreens and recessed alloy wheels. Separate cabin panels define the windows and their frames. Two body types ( sedan and SUV ) are mixed deterministically across the fleet, and the taxi colour gets its own sedan with a roof sign, so a parked row reads as different vehicles rather than one mould.

Each geometry is built once per type and shared; cars are grouped by body type with per-instance paint, so each group is a single instanced draw that assigns paint, glass, tyres and lamps using a baked `partId`, panel UVs and canonical-space masks.

The canonical model stands with its wheels on `y = 0`, centred in X / Z, facing `+Z`, so a placement whose local `+Z` faces the road parks it nose-out.

## Code Example

```js
const cars = new CarGenerator();
scene.add( cars.build( placements ) ); // placements: { matrix: Matrix4, color }[]
```

<a id="Constructor"></a>

## Constructor

### new CarGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/city/CarGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/city/CarGenerator.js)
