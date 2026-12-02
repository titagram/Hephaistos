> Three.js r187 · Core / Scenes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Scene.html.md) · [API online](https://threejs.org/docs/pages/Scene.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Scene"></a>

# Scene

Scenes allow you to set up what is to be rendered and where by three.js. This is where you place 3D objects like meshes, lines or lights.

<a id="Constructor"></a>

## Constructor

### new Scene()

Constructs a new scene.

<a id="Properties"></a>

## Properties

<a id="background"></a>

### .background : Color | Texture

Defines the background of the scene. Valid inputs are:

*   A color for defining a uniform colored background.
*   A texture for defining a (flat) textured background.
*   Cube textures or equirectangular textures for defining a skybox.

Default is `null`.

<a id="backgroundBlurriness"></a>

### .backgroundBlurriness : number

Sets the blurriness of the background. Only influences environment maps assigned to [Scene#background](#background). Valid input is a float between `0` and `1`.

Default is `0`.

<a id="backgroundIntensity"></a>

### .backgroundIntensity : number

Attenuates the color of the background. Only applies to background textures.

Default is `1`.

<a id="backgroundRotation"></a>

### .backgroundRotation : Euler

The rotation of the background in radians. Only influences environment maps assigned to [Scene#background](#background).

Default is `(0,0,0)`.

<a id="environment"></a>

### .environment : Texture

Sets the environment map for all physical materials in the scene. However, it's not possible to overwrite an existing texture assigned to the `envMap` material property.

Default is `null`.

<a id="environmentIntensity"></a>

### .environmentIntensity : number

Attenuates the color of the environment. Only influences environment maps assigned to [Scene#environment](#environment).

Default is `1`.

<a id="environmentRotation"></a>

### .environmentRotation : Euler

The rotation of the environment map in radians. Only influences physical materials in the scene when [Scene#environment](#environment) is used.

Default is `(0,0,0)`.

<a id="fog"></a>

### .fog : Fog | FogExp2

A fog instance defining the type of fog that affects everything rendered in the scene.

Default is `null`.

<a id="isScene"></a>

### .isScene : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="overrideMaterial"></a>

### .overrideMaterial : Material

Forces everything in the scene to be rendered with the defined material. It is possible to exclude materials from override by setting [Material#allowOverride](Material.md#allowOverride) to `false`.

Default is `null`.

<a id="Source"></a>

## Source

[src/scenes/Scene.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/scenes/Scene.js)
