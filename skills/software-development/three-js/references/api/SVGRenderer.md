> Three.js r187 · Addons / Renderers · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SVGRenderer.html.md) · [API online](https://threejs.org/docs/pages/SVGRenderer.html)

<a id="SVGRenderer"></a>

# SVGRenderer

This renderer an be used to render geometric data using SVG. The produced vector graphics are particular useful in the following use cases:

*   Animated logos or icons.
*   Interactive 2D/3D diagrams or graphs.
*   Interactive maps.
*   Complex or animated user interfaces.

`SVGRenderer` has various advantages. It produces crystal-clear and sharp output which is independent of the actual viewport resolution.SVG elements can be styled via CSS. And they have good accessibility since it's possible to add metadata like title or description (useful for search engines or screen readers).

There are, however, some important limitations:

*   No advanced shading.
*   No texture support.
*   No shadow support.

<a id="Import"></a>

## Import

SVGRenderer is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { SVGRenderer } from 'three/addons/renderers/SVGRenderer.js';
```

<a id="Constructor"></a>

## Constructor

### new SVGRenderer()

Constructs a new SVG renderer.

<a id="Properties"></a>

## Properties

<a id="autoClear"></a>

### .autoClear : boolean

Whether to automatically perform a clear before a render call or not.

Default is `true`.

<a id="domElement"></a>

### .domElement : SVGSVGElement

The DOM where the renderer appends its child-elements.

<a id="info"></a>

### .info : Object

Provides information about the number of rendered vertices and faces.

<a id="outputColorSpace"></a>

### .outputColorSpace : SRGBColorSpace | LinearSRGBColorSpace

The output color space.

Default is `SRGBColorSpace`.

<a id="overdraw"></a>

### .overdraw : number

Number of fractional pixels to enlarge polygons in order to prevent anti-aliasing gaps. Range is `[0,1]`.

Default is `0.5`.

<a id="sortElements"></a>

### .sortElements : boolean

Whether to sort elements or not.

Default is `true`.

<a id="sortObjects"></a>

### .sortObjects : boolean

Whether to sort 3D objects or not.

Default is `true`.

<a id="Methods"></a>

## Methods

### .clear()

Performs a manual clear with the defined clear color.

<a id="getSize"></a>

### .getSize() : Object

Returns an object containing the width and height of the renderer.

**Returns:** The size of the renderer.

<a id="render"></a>

### .render( scene : Object3D, camera : Camera )

Renders the given scene using the given camera.

**scene**

A scene or any other type of 3D object.

**camera**

The camera.

<a id="setClearColor"></a>

### .setClearColor( color : number | Color | string )

Sets the clear color.

**color**

The clear color to set.

<a id="setPrecision"></a>

### .setPrecision( precision : number )

Sets the precision of the data used to create a paths.

**precision**

The precision to set.

<a id="setQuality"></a>

### .setQuality( quality : 'low' | 'high' )

Sets the render quality. Setting to `high` makes the browser improve SVG quality over rendering speed and geometric precision.

**quality**

The quality.

<a id="setSize"></a>

### .setSize( width : number, height : number )

Resizes the renderer to the given width and height.

**width**

The width of the renderer.

**height**

The height of the renderer.

<a id="Source"></a>

## Source

[examples/jsm/renderers/SVGRenderer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/renderers/SVGRenderer.js)
