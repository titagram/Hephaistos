> Three.js r187 · Addons / Controls · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/TransformControls.html.md) · [API online](https://threejs.org/docs/pages/TransformControls.html)

*Inheritance: EventDispatcher → Controls →*

<a id="TransformControls"></a>

# TransformControls

This class can be used to transform objects in 3D space by adapting a similar interaction model of DCC tools like Blender. Unlike other controls, it is not intended to transform the scene's camera.

`TransformControls` expects that its attached 3D object is part of the scene graph.

<a id="Import"></a>

## Import

TransformControls is an addon, and must be imported explicitly, see [Installation#Addons](https://threejs.org/manual/pages/installation.html#addons).

```js
import { TransformControls } from 'three/addons/controls/TransformControls.js';
```

<a id="Constructor"></a>

## Constructor

### new TransformControls( camera : Camera, domElement : HTMLElement )

Constructs a new controls instance.

**camera**

The camera of the rendered scene.

**domElement**

The HTML element used for event listeners.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="axis"></a>

### .axis : string

The current transformation axis.

<a id="camera"></a>

### .camera : Camera

The camera of the rendered scene.

<a id="dragging"></a>

### .dragging : boolean (readonly)

Whether dragging is currently performed or not.

Default is `false`.

<a id="maxX"></a>

### .maxX : number

The maximum allowed X position during translation.

Default is `Infinity`.

<a id="maxY"></a>

### .maxY : number

The maximum allowed Y position during translation.

Default is `Infinity`.

<a id="maxZ"></a>

### .maxZ : number

The maximum allowed Z position during translation.

Default is `Infinity`.

<a id="minX"></a>

### .minX : number

The minimum allowed X position during translation.

Default is `-Infinity`.

<a id="minY"></a>

### .minY : number

The minimum allowed y position during translation.

Default is `-Infinity`.

<a id="minZ"></a>

### .minZ : number

The minimum allowed z position during translation.

Default is `-Infinity`.

<a id="mode"></a>

### .mode : 'translate' | 'rotate' | 'scale'

The current transformation axis.

Default is `'translate'`.

<a id="rotationSnap"></a>

### .rotationSnap : number

By default, 3D objects are continuously rotated. If you set this property to a numeric value (radians), you can define in which steps the 3D object should be rotated.

Default is `null`.

<a id="scaleSnap"></a>

### .scaleSnap : number

By default, 3D objects are continuously scaled. If you set this property to a numeric value, you can define in which steps the 3D object should be scaled.

Default is `null`.

<a id="showE"></a>

### .showE : boolean

Whether the e rotation helper should be visible or not.

Default is `true`.

<a id="showX"></a>

### .showX : boolean

Whether the x-axis helper should be visible or not.

Default is `true`.

<a id="showXY"></a>

### .showXY : boolean

Whether the xy-plane helper should be visible or not.

Default is `true`.

<a id="showXYZE"></a>

### .showXYZE : boolean

Whether the xyze rotation helper should be visible or not.

Default is `true`.

<a id="showXZ"></a>

### .showXZ : boolean

Whether the xz-axis helper should be visible or not.

Default is `true`.

<a id="showY"></a>

### .showY : boolean

Whether the y-axis helper should be visible or not.

Default is `true`.

<a id="showYZ"></a>

### .showYZ : boolean

Whether the yz-plane helper should be visible or not.

Default is `true`.

<a id="showZ"></a>

### .showZ : boolean

Whether the z-axis helper should be visible or not.

Default is `true`.

<a id="size"></a>

### .size : number

The size of the helper UI (axes/planes).

Default is `1`.

<a id="space"></a>

### .space : 'world' | 'local'

Defines in which coordinate space transformations should be performed.

Default is `'world'`.

<a id="translationSnap"></a>

### .translationSnap : number

By default, 3D objects are continuously translated. If you set this property to a numeric value (world units), you can define in which steps the 3D object should be translated.

Default is `null`.

<a id="viewport"></a>

### .viewport : Vector4

The viewport rectangle, in logical (CSS) pixels with the origin at the lower-left of the canvas. Set this when the renderer uses a sub-canvas viewport so pointer coordinates map to the correct region. If `null`, the full canvas is used.

Default is `null`.

<a id="Methods"></a>

## Methods

<a id="attach"></a>

### .attach( object : Object3D ) : TransformControls

Sets the 3D object that should be transformed and ensures the controls UI is visible.

**object**

The 3D object that should be transformed.

**Returns:** A reference to this controls.

<a id="detach"></a>

### .detach() : TransformControls

Removes the current 3D object from the controls and makes the helper UI invisible.

**Returns:** A reference to this controls.

<a id="getHelper"></a>

### .getHelper() : TransformControlsRoot

Returns the visual representation of the controls. Add the helper to your scene to visually transform the attached 3D object.

**Returns:** The helper.

<a id="getMode"></a>

### .getMode() : 'translate' | 'rotate' | 'scale'

Returns the transformation mode.

**Returns:** The transformation mode.

<a id="getRaycaster"></a>

### .getRaycaster() : Raycaster

Returns the raycaster that is used for user interaction. This object is shared between all instances of `TransformControls`.

**Returns:** The internal raycaster.

### .reset()

Resets the object's position, rotation and scale to when the current transform began.

<a id="setColors"></a>

### .setColors( xAxis : number | Color | string, yAxis : number | Color | string, zAxis : number | Color | string, active : number | Color | string )

Sets the colors of the control's gizmo.

**xAxis**

The x-axis color.

**yAxis**

The y-axis color.

**zAxis**

The z-axis color.

**active**

The color for active elements.

<a id="setMode"></a>

### .setMode( mode : 'translate' | 'rotate' | 'scale' )

Sets the given transformation mode.

**mode**

The transformation mode to set.

<a id="setRotationSnap"></a>

### .setRotationSnap( rotationSnap : number )

Sets the rotation snap.

**rotationSnap**

The rotation snap to set.

<a id="setScaleSnap"></a>

### .setScaleSnap( scaleSnap : number )

Sets the scale snap.

**scaleSnap**

The scale snap to set.

<a id="setSize"></a>

### .setSize( size : number )

Sets the size of the helper UI.

**size**

The size to set.

<a id="setSpace"></a>

### .setSpace( space : 'world' | 'local' )

Sets the coordinate space in which transformations are applied.

**space**

The space to set.

<a id="setTranslationSnap"></a>

### .setTranslationSnap( translationSnap : number )

Sets the translation snap.

**translationSnap**

The translation snap to set.

<a id="Events"></a>

## Events

### .change

Fires if any type of change (object or property change) is performed. Property changes are separate events you can add event listeners to. The event type is "propertyname-changed".

<a id="Type"></a>

##### Type:

*   Object

<a id="mouseDown"></a>

### .mouseDown

Fires if a pointer (mouse/touch) becomes active.

##### Type:

*   Object

<a id="mouseUp"></a>

### .mouseUp

Fires if a pointer (mouse/touch) is no longer active.

##### Type:

*   Object

<a id="objectChange"></a>

### .objectChange

Fires if the controlled 3D object is changed.

##### Type:

*   Object

<a id="Source"></a>

## Source

[examples/jsm/controls/TransformControls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/examples/jsm/controls/TransformControls.js)
