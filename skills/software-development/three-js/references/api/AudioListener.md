> Three.js r187 · Core / Audio · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AudioListener.html.md) · [API online](https://threejs.org/docs/pages/AudioListener.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="AudioListener"></a>

# AudioListener

The class represents a virtual listener of the all positional and non-positional audio effects in the scene. A three.js application usually creates a single listener. It is a mandatory constructor parameter for audios entities like [Audio](Audio.md) and [PositionalAudio](PositionalAudio.md).

In most cases, the listener object is a child of the camera. So the 3D transformation of the camera represents the 3D transformation of the listener.

<a id="Constructor"></a>

## Constructor

### new AudioListener()

Constructs a new audio listener.

<a id="Properties"></a>

## Properties

<a id="context"></a>

### .context : AudioContext (readonly)

The native audio context.

<a id="filter"></a>

### .filter : AudioNode (readonly)

An optional filter.

Defined via [AudioListener#setFilter](#setFilter).

Default is `null`.

<a id="gain"></a>

### .gain : GainNode (readonly)

The gain node used for volume control.

<a id="timeDelta"></a>

### .timeDelta : number (readonly)

Time delta values required for `linearRampToValueAtTime()` usage.

Default is `0`.

<a id="Methods"></a>

## Methods

<a id="getFilter"></a>

### .getFilter() : AudioNode

Returns the current set filter.

**Returns:** The filter.

<a id="getInput"></a>

### .getInput() : GainNode

Returns the listener's input node.

This method is used by other audio nodes to connect to this listener.

**Returns:** The input node.

<a id="getMasterVolume"></a>

### .getMasterVolume() : number

Returns the applications master volume.

**Returns:** The master volume.

<a id="removeFilter"></a>

### .removeFilter() : AudioListener

Removes the current filter from this listener.

**Returns:** A reference to this listener.

<a id="setFilter"></a>

### .setFilter( value : AudioNode ) : AudioListener

Sets the given filter to this listener.

**value**

The filter to set.

**Returns:** A reference to this listener.

<a id="setMasterVolume"></a>

### .setMasterVolume( value : number ) : AudioListener

Sets the applications master volume. This volume setting affects all audio nodes in the scene.

**value**

The master volume to set.

**Returns:** A reference to this listener.

<a id="Source"></a>

## Source

[src/audio/AudioListener.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/audio/AudioListener.js)
