> Three.js r187 · Core / Animation · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/PropertyBinding.html.md) · [API online](https://threejs.org/docs/pages/PropertyBinding.html)

<a id="PropertyBinding"></a>

# PropertyBinding

This holds a reference to a real property in the scene graph; used internally.

<a id="Constructor"></a>

## Constructor

### new PropertyBinding( rootNode : Object, path : string, parsedPath : Object )

Constructs a new property binding.

**rootNode**

The root node.

**path**

The path.

**parsedPath**

The parsed path.

<a id="Properties"></a>

## Properties

<a id="node"></a>

### .node : Object

The object owns the animated property.

<a id="parsedPath"></a>

### .parsedPath : Object

An object holding information about the path.

<a id="path"></a>

### .path : string

The object path to the animated property.

<a id="rootNode"></a>

### .rootNode : Object3D | Skeleton

The root node.

<a id="Methods"></a>

## Methods

### .bind()

Creates a getter / setter pair for the property tracked by this binding.

### .unbind()

Unbinds the property.

## Static Methods

<a id="create"></a>

### .create( root : Object, path : string, parsedPath : Object ) : PropertyBinding | Composite

Factory method for creating a property binding from the given parameters.

**root**

The root node.

**path**

The path.

**parsedPath**

The parsed path.

**Returns:** The created property binding or composite.

<a id="findNode"></a>

### .findNode( root : Object, nodeName : string | number ) : Object

Searches for a node in the hierarchy of the given root object by the given node name.

**root**

The root object.

**nodeName**

The name of the node.

**Returns:** The found node. Returns `null` if no object was found.

<a id="parseTrackName"></a>

### .parseTrackName( trackName : string ) : Object

Parses the given track name (an object path to an animated property) and returns an object with information about the path. Matches strings in the following forms:

*   nodeName.property
*   nodeName.property\[accessor\]
*   nodeName.material.property\[accessor\]
*   uuid.property\[accessor\]
*   uuid.objectName\[objectIndex\].propertyName\[propertyIndex\]
*   parentName/nodeName.property
*   parentName/parentName/nodeName.property\[index\]
*   .bone\[Armature.DEF\_cog\].position
*   scene:helium\_balloon\_model:helium\_balloon\_model.position

**trackName**

The track name to parse.

**Returns:** The parsed track name as an object.

<a id="sanitizeNodeName"></a>

### .sanitizeNodeName( name : string ) : string

Replaces spaces with underscores and removes unsupported characters from node names, to ensure compatibility with parseTrackName().

**name**

Node name to be sanitized.

**Returns:** The sanitized node name.

<a id="Source"></a>

## Source

[src/animation/PropertyBinding.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/animation/PropertyBinding.js)
