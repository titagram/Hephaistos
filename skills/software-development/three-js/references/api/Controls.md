> Three.js r187 · Core / Extras · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Controls.html.md) · [API online](https://threejs.org/docs/pages/Controls.html)

*Inheritance: EventDispatcher →*

<a id="Controls"></a>

# Controls

Abstract base class for controls.

<a id="Constructor"></a>

## Constructor

### new Controls( object : Object3D, domElement : HTMLElement ) (abstract)

Constructs a new controls instance.

**object**

The object that is managed by the controls.

**domElement**

The HTML element used for event listeners.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="domElement"></a>

### .domElement : HTMLElement

The HTML element used for event listeners.

Default is `null`.

<a id="enabled"></a>

### .enabled : boolean

Whether the controls responds to user input or not.

Default is `true`.

<a id="keys"></a>

### .keys : Object

This object defines the keyboard input of the controls.

<a id="mouseButtons"></a>

### .mouseButtons : Object

This object defines what type of actions are assigned to the available mouse buttons. It depends on the control implementation what kind of mouse buttons and actions are supported.

<a id="object"></a>

### .object : Object3D

The object that is managed by the controls.

<a id="state"></a>

### .state : number

The internal state of the controls.

Default is `-1`.

<a id="touches"></a>

### .touches : Object

This object defines what type of actions are assigned to what kind of touch interaction. It depends on the control implementation what kind of touch interaction and actions are supported.

<a id="Methods"></a>

## Methods

<a id="connect"></a>

### .connect( element : HTMLElement )

Connects the controls to the DOM. This method has so called "side effects" since it adds the module's event listeners to the DOM.

**element**

The DOM element to connect to.

### .disconnect()

Disconnects the controls from the DOM.

### .dispose()

Call this method if you no longer want use to the controls. It frees all internal resources and removes all event listeners.

<a id="update"></a>

### .update( delta : number )

Controls should implement this method if they have to update their internal state per simulation step.

**delta**

The time delta in seconds.

<a id="Source"></a>

## Source

[src/extras/Controls.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/extras/Controls.js)
