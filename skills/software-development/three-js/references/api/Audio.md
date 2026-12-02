> Three.js r187 · Core / Audio · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/Audio.html.md) · [API online](https://threejs.org/docs/pages/Audio.html)

*Inheritance: EventDispatcher → Object3D →*

<a id="Audio"></a>

# Audio

Represents a non-positional ( global ) audio object.

This and related audio modules make use of the [Web Audio API](https://www.w3.org/TR/webaudio-1.1/).

## Code Example

```js
// create an AudioListener and add it to the camera
const listener = new THREE.AudioListener();
camera.add( listener );
// create a global audio source
const sound = new THREE.Audio( listener );
// load a sound and set it as the Audio object's buffer
const audioLoader = new THREE.AudioLoader();
audioLoader.load( 'sounds/ambient.ogg', function( buffer ) {
	sound.setBuffer( buffer );
	sound.setLoop( true );
	sound.setVolume( 0.5 );
	sound.play();
});
```

<a id="Constructor"></a>

## Constructor

### new Audio( listener : AudioListener )

Constructs a new audio.

**listener**

The global audio listener.

<a id="Properties"></a>

## Properties

<a id="autoplay"></a>

### .autoplay : boolean

Whether to start playback automatically or not.

Default is `false`.

<a id="buffer"></a>

### .buffer : AudioBuffer (readonly)

A reference to an audio buffer.

Defined via [Audio#setBuffer](#setBuffer).

Default is `null`.

<a id="context"></a>

### .context : AudioContext (readonly)

The audio context.

<a id="detune"></a>

### .detune : number (readonly)

Modify pitch, measured in cents. +/- 100 is a semitone. +/- 1200 is an octave.

Defined via [Audio#setDetune](#setDetune).

Default is `0`.

<a id="duration"></a>

### .duration : undefined | number

Overrides the default duration of the audio.

Default is `undefined`.

<a id="filters"></a>

### .filters : Array.<AudioNode> (readonly)

Can be used to apply a variety of low-order filters to create more complex sound effects e.g. via `BiquadFilterNode`.

The property is automatically set by [Audio#setFilters](#setFilters).

<a id="gain"></a>

### .gain : GainNode (readonly)

The gain node used for volume control.

<a id="hasPlaybackControl"></a>

### .hasPlaybackControl : boolean (readonly)

Indicates whether the audio playback can be controlled with method like [Audio#play](#play) or [Audio#pause](#pause).

This flag will be automatically set when audio sources are defined.

Default is `true`.

<a id="isPlaying"></a>

### .isPlaying : boolean (readonly)

Indicates whether the audio is playing or not.

This flag will be automatically set when using [Audio#play](#play), [Audio#pause](#pause), [Audio#stop](#stop).

Default is `false`.

<a id="listener"></a>

### .listener : AudioListener (readonly)

The global audio listener.

<a id="loop"></a>

### .loop : boolean (readonly)

Whether the audio should loop or not.

Defined via [Audio#setLoop](#setLoop).

Default is `false`.

<a id="loopEnd"></a>

### .loopEnd : number

Defines where in the audio buffer the replay should stop, in seconds.

Default is `0`.

<a id="loopStart"></a>

### .loopStart : number

Defines where in the audio buffer the replay should start, in seconds.

Default is `0`.

<a id="offset"></a>

### .offset : number

An offset to the time within the audio buffer the playback should begin, in seconds.

Default is `0`.

<a id="playbackRate"></a>

### .playbackRate : number (readonly)

The playback speed.

Defined via [Audio#setPlaybackRate](#setPlaybackRate).

Default is `1`.

<a id="source"></a>

### .source : AudioNode (readonly)

Holds a reference to the current audio source.

The property is automatically by one of the `set*()` methods.

Default is `null`.

<a id="sourceType"></a>

### .sourceType : 'empty' | 'audioNode' | 'mediaNode' | 'mediaStreamNode' | 'buffer' (readonly)

Defines the source type.

The property is automatically set by one of the `set*()` methods.

Default is `'empty'`.

<a id="Methods"></a>

## Methods

<a id="connect"></a>

### .connect() : Audio

Connects to the audio source. This is used internally on initialisation and when setting / removing filters.

**Returns:** A reference to this instance.

<a id="disconnect"></a>

### .disconnect() : Audio | undefined

Disconnects to the audio source. This is used internally on initialisation and when setting / removing filters.

**Returns:** A reference to this instance.

<a id="getDetune"></a>

### .getDetune() : number

Returns the detuning of oscillation in cents.

**Returns:** The detuning of oscillation in cents.

<a id="getFilter"></a>

### .getFilter() : AudioNode | undefined

Returns the first filter in the list of filters.

**Returns:** The first filter in the list of filters.

<a id="getFilters"></a>

### .getFilters() : Array.<AudioNode>

Returns the current set filters.

**Returns:** The list of filters.

<a id="getLoop"></a>

### .getLoop() : boolean

Returns the loop flag.

Can only be used with compatible audio sources that allow playback control.

**Returns:** Whether the audio should loop or not.

<a id="getOutput"></a>

### .getOutput() : GainNode

Returns the output audio node.

**Returns:** The output node.

<a id="getPlaybackRate"></a>

### .getPlaybackRate() : number

Returns the current playback rate.

**Returns:** The playback rate.

<a id="getVolume"></a>

### .getVolume() : number

Returns the volume.

**Returns:** The volume.

<a id="onEnded"></a>

### .onEnded()

Automatically called when playback finished.

<a id="pause"></a>

### .pause() : Audio | undefined

Pauses the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

**Returns:** A reference to this instance.

<a id="play"></a>

### .play( delay : number ) : Audio | undefined

Starts the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

**delay**

The delay, in seconds, at which the audio should start playing.

Default is `0`.

**Returns:** A reference to this instance.

<a id="setBuffer"></a>

### .setBuffer( audioBuffer : AudioBuffer ) : Audio

Sets the given audio buffer as the source of this instance.

[Audio#sourceType](#sourceType) is set to `buffer` and [Audio#hasPlaybackControl](#hasPlaybackControl) to `true`.

**audioBuffer**

The audio buffer.

**Returns:** A reference to this instance.

<a id="setDetune"></a>

### .setDetune( value : number ) : Audio

Defines the detuning of oscillation in cents.

**value**

The detuning of oscillation in cents.

**Returns:** A reference to this instance.

<a id="setFilter"></a>

### .setFilter( filter : AudioNode ) : Audio

Applies a single filter node to the audio.

**filter**

The filter to set.

**Returns:** A reference to this instance.

<a id="setFilters"></a>

### .setFilters( value : Array.<AudioNode> ) : Audio

Sets an array of filters and connects them with the audio source.

**value**

A list of filters.

**Returns:** A reference to this instance.

<a id="setLoop"></a>

### .setLoop( value : boolean ) : Audio | undefined

Sets the loop flag.

Can only be used with compatible audio sources that allow playback control.

**value**

Whether the audio should loop or not.

**Returns:** A reference to this instance.

<a id="setLoopEnd"></a>

### .setLoopEnd( value : number ) : Audio

Sets the loop end value which defines where in the audio buffer the replay should stop, in seconds.

**value**

The loop end value.

**Returns:** A reference to this instance.

<a id="setLoopStart"></a>

### .setLoopStart( value : number ) : Audio

Sets the loop start value which defines where in the audio buffer the replay should start, in seconds.

**value**

The loop start value.

**Returns:** A reference to this instance.

<a id="setMediaElementSource"></a>

### .setMediaElementSource( mediaElement : HTMLMediaElement ) : Audio

Sets the given media element as the source of this instance.

[Audio#sourceType](#sourceType) is set to `mediaNode` and [Audio#hasPlaybackControl](#hasPlaybackControl) to `false`.

**mediaElement**

The media element.

**Returns:** A reference to this instance.

<a id="setMediaStreamSource"></a>

### .setMediaStreamSource( mediaStream : MediaStream ) : Audio

Sets the given media stream as the source of this instance.

[Audio#sourceType](#sourceType) is set to `mediaStreamNode` and [Audio#hasPlaybackControl](#hasPlaybackControl) to `false`.

**mediaStream**

The media stream.

**Returns:** A reference to this instance.

<a id="setNodeSource"></a>

### .setNodeSource( audioNode : AudioNode ) : Audio

Sets the given audio node as the source of this instance.

[Audio#sourceType](#sourceType) is set to `audioNode` and [Audio#hasPlaybackControl](#hasPlaybackControl) to `false`.

**audioNode**

The audio node like an instance of `OscillatorNode`.

**Returns:** A reference to this instance.

<a id="setPlaybackRate"></a>

### .setPlaybackRate( value : number ) : Audio | undefined

Sets the playback rate.

Can only be used with compatible audio sources that allow playback control.

**value**

The playback rate to set.

**Returns:** A reference to this instance.

<a id="setVolume"></a>

### .setVolume( value : number ) : Audio

Sets the volume.

**value**

The volume to set.

**Returns:** A reference to this instance.

<a id="stop"></a>

### .stop( delay : number ) : Audio | undefined

Stops the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

**delay**

The delay, in seconds, at which the audio should stop playing.

Default is `0`.

**Returns:** A reference to this instance.

<a id="Source"></a>

## Source

[src/audio/Audio.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/audio/Audio.js)
