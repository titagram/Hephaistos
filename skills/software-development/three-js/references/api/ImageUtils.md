> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/ImageUtils.html.md) · [API online](https://threejs.org/docs/pages/ImageUtils.html)

<a id="ImageUtils"></a>

# ImageUtils

A class containing utility functions for images.

## Static Methods

<a id="getDataURL"></a>

### .getDataURL( image : HTMLImageElement | HTMLCanvasElement, type : string ) : string

Returns a data URI containing a representation of the given image.

**image**

The image object.

**type**

Indicates the image format.

Default is `'image/png'`.

**Returns:** The data URI.

<a id="sRGBToLinear"></a>

### .sRGBToLinear( image : HTMLImageElement | HTMLCanvasElement | ImageBitmap | Object ) : HTMLCanvasElement | Object

Converts the given sRGB image data to linear color space.

**image**

The image object.

**Returns:** The converted image.

<a id="Source"></a>

## Source

[src/extras/ImageUtils.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/ImageUtils.js)
