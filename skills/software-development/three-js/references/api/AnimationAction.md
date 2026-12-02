> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/AnimationAction.html.md) · [API online](https://threejs.org/docs/pages/AnimationAction.html)

<a id="AnimationAction"></a>

# AnimationAction

An instance of `AnimationAction` schedules the playback of an animation which is stored in [AnimationClip](AnimationClip.md).

<a id="Constructor"></a>

## Constructor

### new AnimationAction( mixer : AnimationMixer, clip : AnimationClip, localRoot : Object3D, blendMode : NormalAnimationBlendMode | AdditiveAnimationBlendMode )

Constructs a new animation action.

**mixer**

The mixer that is controlled by this action.

**clip**

The animation clip that holds the actual keyframes.

**localRoot**

The root object on which this action is performed.

Default is `null`.

**blendMode**

The blend mode.

<a id="Properties"></a>

## Properties

<a id="blendMode"></a>

### .blendMode : NormalAnimationBlendMode | AdditiveAnimationBlendMode

Defines how the animation is blended/combined when two or more animations are simultaneously played.

<a id="clampWhenFinished"></a>

### .clampWhenFinished : boolean

If set to true the animation will automatically be paused on its last frame.

If set to false, [AnimationAction#enabled](#enabled) will automatically be switched to `false` when the last loop of the action has finished, so that this action has no further impact.

Note: This member has no impact if the action is interrupted (it has only an effect if its last loop has really finished).

Default is `false`.

<a id="enabled"></a>

### .enabled : boolean

If set to `false`, the action is disabled so it has no impact.

When the action is re-enabled, the animation continues from its current time (setting `enabled` to `false` doesn't reset the action).

Default is `true`.

<a id="loop"></a>

### .loop : LoopRepeat | LoopOnce | LoopPingPong

The loop mode, set via [AnimationAction#setLoop](#setLoop).

Default is `LoopRepeat`.

<a id="paused"></a>

### .paused : boolean

If set to `true`, the playback of the action is paused.

Default is `false`.

<a id="repetitions"></a>

### .repetitions : number

The number of repetitions of the performed clip over the course of this action. Can be set via [AnimationAction#setLoop](#setLoop).

Setting this number has no effect if [AnimationAction#loop](#loop) is set to `THREE:LoopOnce`.

Default is `Infinity`.

<a id="time"></a>

### .time : number

The local time of this action (in seconds, starting with `0`).

The value gets clamped or wrapped to `[0,clip.duration]` (according to the loop state).

Default is `0`.

<a id="timeScale"></a>

### .timeScale : number

Scaling factor for the [AnimationAction#time](#time). A value of `0` causes the animation to pause. Negative values cause the animation to play backwards.

Default is `1`.

<a id="weight"></a>

### .weight : number

The degree of influence of this action (in the interval `[0, 1]`). Values between `0` (no impact) and `1` (full impact) can be used to blend between several actions.

Default is `1`.

<a id="zeroSlopeAtEnd"></a>

### .zeroSlopeAtEnd : boolean

Enables smooth interpolation without separate clips for start, loop and end.

Default is `true`.

<a id="zeroSlopeAtStart"></a>

### .zeroSlopeAtStart : boolean

Enables smooth interpolation without separate clips for start, loop and end.

Default is `true`.

<a id="Methods"></a>

## Methods

<a id="crossFadeFrom"></a>

### .crossFadeFrom( fadeOutAction : AnimationAction, duration : number, warp : boolean ) : AnimationAction

Causes this action to fade in and the given action to fade out, within the passed time interval.

**fadeOutAction**

The animation action to fade out.

**duration**

The duration of the fade.

**warp**

Whether warping should be used or not.

Default is `false`.

**Returns:** A reference to this animation action.

<a id="crossFadeTo"></a>

### .crossFadeTo( fadeInAction : AnimationAction, duration : number, warp : boolean ) : AnimationAction

Causes this action to fade out and the given action to fade in, within the passed time interval.

**fadeInAction**

The animation action to fade in.

**duration**

The duration of the fade.

**warp**

Whether warping should be used or not.

Default is `false`.

**Returns:** A reference to this animation action.

<a id="fadeIn"></a>

### .fadeIn( duration : number ) : AnimationAction

Fades the animation in by increasing its weight gradually from `0` to `1`, within the passed time interval.

**duration**

The duration of the fade.

**Returns:** A reference to this animation action.

<a id="fadeOut"></a>

### .fadeOut( duration : number ) : AnimationAction

Fades the animation out by decreasing its weight gradually from `1` to `0`, within the passed time interval.

**duration**

The duration of the fade.

**Returns:** A reference to this animation action.

<a id="getClip"></a>

### .getClip() : AnimationClip

Returns the animation clip of this animation action.

**Returns:** The animation clip.

<a id="getEffectiveTimeScale"></a>

### .getEffectiveTimeScale() : number

Returns the effective time scale of this action.

**Returns:** The effective time scale.

<a id="getEffectiveWeight"></a>

### .getEffectiveWeight() : number

Returns the effective weight of this action.

**Returns:** The effective weight.

<a id="getMixer"></a>

### .getMixer() : AnimationMixer

Returns the animation mixer of this animation action.

**Returns:** The animation mixer.

<a id="getRoot"></a>

### .getRoot() : Object3D

Returns the root object of this animation action.

**Returns:** The root object.

<a id="halt"></a>

### .halt( duration : number ) : AnimationAction

Decelerates this animation's speed to `0` within the passed time interval.

**duration**

The duration.

**Returns:** A reference to this animation action.

<a id="isRunning"></a>

### .isRunning() : boolean

Returns `true` if the animation is running.

**Returns:** Whether the animation is running or not.

<a id="isScheduled"></a>

### .isScheduled() : boolean

Returns `true` when [AnimationAction#play](#play) has been called.

**Returns:** Whether the animation is scheduled or not.

<a id="play"></a>

### .play() : AnimationAction

Starts the playback of the animation.

**Returns:** A reference to this animation action.

<a id="reset"></a>

### .reset() : AnimationAction

Resets the playback of the animation.

**Returns:** A reference to this animation action.

<a id="setDuration"></a>

### .setDuration( duration : number ) : AnimationAction

Sets the duration for a single loop of this action.

**duration**

The duration to set.

**Returns:** A reference to this animation action.

<a id="setEffectiveTimeScale"></a>

### .setEffectiveTimeScale( timeScale : number ) : AnimationAction

Sets the effective time scale of this action.

An action has no effect and thus an effective time scale of zero when the action is paused.

**timeScale**

The time scale to set.

**Returns:** A reference to this animation action.

<a id="setEffectiveWeight"></a>

### .setEffectiveWeight( weight : number ) : AnimationAction

Sets the effective weight of this action.

An action has no effect and thus an effective weight of zero when the action is disabled.

**weight**

The weight to set.

**Returns:** A reference to this animation action.

<a id="setLoop"></a>

### .setLoop( mode : LoopRepeat | LoopOnce | LoopPingPong, repetitions : number ) : AnimationAction

Configures the loop settings for this action.

**mode**

The loop mode.

**repetitions**

The number of repetitions.

**Returns:** A reference to this animation action.

<a id="startAt"></a>

### .startAt( time : number ) : AnimationAction

Defines the time when the animation should start.

**time**

The start time in seconds.

**Returns:** A reference to this animation action.

<a id="stop"></a>

### .stop() : AnimationAction

Stops the playback of the animation.

**Returns:** A reference to this animation action.

<a id="stopFading"></a>

### .stopFading() : AnimationAction

Stops any fading which is applied to this action.

**Returns:** A reference to this animation action.

<a id="stopWarping"></a>

### .stopWarping() : AnimationAction

Stops any scheduled warping which is applied to this action.

**Returns:** A reference to this animation action.

<a id="syncWith"></a>

### .syncWith( action : AnimationAction ) : AnimationAction

Synchronizes this action with the passed other action.

**action**

The action to sync with.

**Returns:** A reference to this animation action.

<a id="warp"></a>

### .warp( startTimeScale : number, endTimeScale : number, duration : number ) : AnimationAction

Changes the playback speed, within the passed time interval, by modifying [AnimationAction#timeScale](#timeScale) gradually from `startTimeScale` to `endTimeScale`.

**startTimeScale**

The start time scale.

**endTimeScale**

The end time scale.

**duration**

The duration.

**Returns:** A reference to this animation action.

<a id="Source"></a>

## Source

[src/animation/AnimationAction.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/AnimationAction.js)
