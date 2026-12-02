> Three.js r187 · Addons / Generators · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StreetlightGenerator.html.md) · [API online](https://threejs.org/docs/pages/StreetlightGenerator.html)

<a id="StreetlightGenerator"></a>

# StreetlightGenerator

A NYC cobra-head streetlight: a tall tapered mast standing at the curb with a curved arm reaching out over the roadway to a drop luminaire. Built once and instanced across a list of placements, dressed with one cheap material that branches on a baked `partId` ( dark metal pole, pale lamp lens ).

The canonical model stands on `y = 0`, centred in X / Z, with the arm reaching toward `+Z`, so a placement whose local `+Z` faces the road throws the lamp over it.

## Code Example

```js
const lights = new StreetlightGenerator();
scene.add( lights.build( placements ) ); // placements: Matrix4[]
```

<a id="Constructor"></a>

## Constructor

### new StreetlightGenerator()

<a id="Source"></a>

## Source

[examples/jsm/generators/city/StreetlightGenerator.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/generators/city/StreetlightGenerator.js)
