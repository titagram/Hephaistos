> Three.js r187 · Addons / Math · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/module-ColorSpaces.html.md) · [API online](https://threejs.org/docs/pages/module-ColorSpaces.html)

<a id="ColorSpaces"></a>

# ColorSpaces

## Static Properties

<a id="DisplayP3ColorSpace"></a>

### .DisplayP3ColorSpace : string (constant)

Display-P3 color space.

<a id="DisplayP3ColorSpaceImpl"></a>

### .DisplayP3ColorSpaceImpl : module:ColorSpaces~ColorSpaceImpl (constant)

Implementation object for the Display-P3 color space.

<a id="ExtendedSRGBColorSpace"></a>

### .ExtendedSRGBColorSpace : string (constant)

Extended-sRGB color space.

<a id="ExtendedSRGBColorSpaceImpl"></a>

### .ExtendedSRGBColorSpaceImpl : module:ColorSpaces~ColorSpaceImpl (constant)

Implementation object for the Extended-sRGB color space.

<a id="LinearDisplayP3ColorSpace"></a>

### .LinearDisplayP3ColorSpace : string (constant)

Display-P3-Linear color space.

<a id="LinearDisplayP3ColorSpaceImpl"></a>

### .LinearDisplayP3ColorSpaceImpl : module:ColorSpaces~ColorSpaceImpl (constant)

Implementation object for the Display-P3-Linear color space.

<a id="LinearRec2020ColorSpace"></a>

### .LinearRec2020ColorSpace : string (constant)

Rec2020-Linear color space.

<a id="LinearRec2020ColorSpaceImpl"></a>

### .LinearRec2020ColorSpaceImpl : module:ColorSpaces~ColorSpaceImpl (constant)

Implementation object for the Rec2020-Linear color space.

## Type Definitions

<a id="ColorSpaceImpl"></a>

### .ColorSpaceImpl

An object holding the color space implementation.

**primaries**  
Array.<number>

The primaries.

**whitePoint**  
Array.<number>

The white point.

**toXYZ**  
[Matrix3](Matrix3.md)

A color space conversion matrix, converting to CIE XYZ.

**fromXYZ**  
[Matrix3](Matrix3.md)

A color space conversion matrix, converting from CIE XYZ.

**luminanceCoefficients**  
Array.<number>

The luminance coefficients.

**workingColorSpaceConfig**  
Object

The working color space config.

**outputColorSpaceConfig**  
Object

The drawing buffer color space config.

<a id="Source"></a>

## Source

[examples/jsm/math/ColorSpaces.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/math/ColorSpaces.js)
