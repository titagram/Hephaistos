> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PropertyMixer.html.md) · [API online](https://threejs.org/docs/pages/PropertyMixer.html)

<a id="PropertyMixer"></a>

# PropertyMixer

Buffered scene graph property that allows weighted accumulation; used internally.

<a id="Constructor"></a>

## Constructor

### new PropertyMixer( binding : PropertyBinding, typeName : string, valueSize : number )

Constructs a new property mixer.

**binding**

The property binding.

**typeName**

The keyframe track type name.

**valueSize**

The keyframe track value size.

<a id="Properties"></a>

## Properties

<a id="binding"></a>

### .binding : PropertyBinding

The property binding.

<a id="cumulativeWeight"></a>

### .cumulativeWeight : number

Accumulated weight of the property binding.

Default is `0`.

<a id="cumulativeWeightAdditive"></a>

### .cumulativeWeightAdditive : number

Accumulated additive weight of the property binding.

Default is `0`.

<a id="referenceCount"></a>

### .referenceCount : number

Number of keyframe tracks referencing this property binding.

Default is `0`.

<a id="useCount"></a>

### .useCount : number

Number of active keyframe tracks currently using this property binding.

Default is `0`.

<a id="valueSize"></a>

### .valueSize : number

The keyframe track value size.

<a id="Methods"></a>

## Methods

<a id="accumulate"></a>

### .accumulate( accuIndex : number, weight : number )

Accumulates data in the `incoming` region into `accu<i>`.

**accuIndex**

The accumulation index.

**weight**

The weight.

<a id="accumulateAdditive"></a>

### .accumulateAdditive( weight : number )

Accumulates data in the `incoming` region into `add`.

**weight**

The weight.

<a id="apply"></a>

### .apply( accuIndex : number )

Applies the state of `accu<i>` to the binding when accus differ.

**accuIndex**

The accumulation index.

<a id="restoreOriginalState"></a>

### .restoreOriginalState()

Applies the state previously taken via [PropertyMixer#saveOriginalState](#saveOriginalState) to the binding.

<a id="saveOriginalState"></a>

### .saveOriginalState()

Remembers the state of the bound property and copy it to both accus.

<a id="Source"></a>

## Source

[src/animation/PropertyMixer.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/PropertyMixer.js)
