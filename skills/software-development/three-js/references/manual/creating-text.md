# Creating Text

> Three.js r187 · [Fonte HTML](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/manual/pages/creating-text.html) · [Manuale online](https://threejs.org/manual/pages/creating-text.html)

There are often times when you might need to use text in your three.js application - here are a couple of ways that you can do so.

<a id="dom-css"></a>

## 1. DOM + CSS

Using HTML is generally the easiest and fastest manner to add text. This is the method used for descriptive overlays in most three.js examples.

You can add content to a

``` js
<div id="info">Description</div>
```

and use CSS markup to position absolutely at a position above all others with a z-index especially if you are running three.js full screen.

``` js
#info {
  position: absolute;
  top: 10px;
  width: 100%;
  text-align: center;
  z-index: 100;
  display:block;
}
```

<a id="use-css2drenderer-or-css3drenderer"></a>

## 2. Use `CSS2DRenderer` or `CSS3DRenderer`

Use these renderers to draw high-quality text contained in DOM elements to your three.js scene. This is similar to 1. except that with these renderers elements can be integrated more tightly and dynamically into the scene.

<a id="draw-text-to-canvas-and-use-as-a-texture"></a>

## 3. Draw text to canvas and use as a `Texture`

Use this method if you wish to draw text easily on a plane in your three.js scene.

<a id="create-a-model-in-your-favourite-3d-application-and-export-to-threejs"></a>

## 4. Create a model in your favourite 3D application and export to three.js

Use this method if you prefer working with your 3d applications and importing the models to three.js.

<a id="procedural-text-geometry"></a>

## 5. Procedural Text Geometry

If you prefer to work purely in THREE.js or to create procedural and dynamic 3D text geometries, you can create a mesh whose geometry is an instance of THREE.TextGeometry:

`new THREE.TextGeometry( text, parameters );`

In order for this to work, however, your TextGeometry will need an instance of THREE.Font to be set on its "font" parameter. See the `TextGeometry` page for more info on how this can be done, descriptions of each accepted parameter, and a list of the JSON fonts that come with the THREE.js distribution itself.

<a id="procedural-text-geometry-examples"></a>

### Examples

[WebGL / geometry / text](https://threejs.org/examples/#webgl_geometry_text)  
[WebGL / shadowmap](https://threejs.org/examples/#webgl_shadowmap)

If Typeface is down, or you want to use a font that is not there, there's a tutorial with a python script for blender that allows you to export text to Three.js's JSON format: <http://www.jaanga.com/2012/03/blender-to-threejs-create-3d-text-with.html>

<a id="bitmap-fonts"></a>

## 6. Bitmap Fonts

BMFonts (bitmap fonts) allow batching glyphs into a single BufferGeometry. BMFont rendering supports word-wrapping, letter spacing, kerning, signed distance fields with standard derivatives, multi-channel signed distance fields, multi-texture fonts, and more. See [three-mesh-ui](https://github.com/felixmariotto/three-mesh-ui) or [three-bmfont-text](https://github.com/Jam3/three-bmfont-text).

Stock fonts are available in projects like [A-Frame Fonts](https://github.com/etiennepinchon/aframe-fonts), or you can create your own from any .TTF font, optimizing to include only characters required for a project.

Some helpful tools:

- [msdf-bmfont-web](http://msdf-bmfont.donmccurdy.com/) *(web-based)*
- [msdf-bmfont-xml](https://github.com/soimy/msdf-bmfont-xml) *(commandline)*
- [hiero](https://github.com/libgdx/libgdx/wiki/Hiero) *(desktop app)*

<a id="troika-text"></a>

## 7. Troika Text

The [troika-three-text](https://www.npmjs.com/package/troika-three-text) package renders quality antialiased text using a similar technique as BMFonts, but works directly with any .TTF or .WOFF font file so you don't have to pregenerate a glyph texture offline. It also adds capabilities including:

- Effects like strokes, drop shadows, and curvature
- The ability to apply any three.js Material, even a custom ShaderMaterial
- Support for font ligatures, scripts with joined letters, and right-to-left/bidirectional layout
- Optimization for large amounts of dynamic text, performing most work off the main thread in a web worker
