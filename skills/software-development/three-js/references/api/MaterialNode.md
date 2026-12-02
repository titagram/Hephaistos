> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/MaterialNode.html.md) · [API online](https://threejs.org/docs/pages/MaterialNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="MaterialNode"></a>

# MaterialNode

This class should simplify the node access to material properties. It internal uses reference nodes to make sure changes to material properties are automatically reflected to predefined TSL objects like e.g. `materialColor`.

<a id="Constructor"></a>

## Constructor

### new MaterialNode( scope : string )

Constructs a new material node.

**scope**

The scope defines what kind of material property is referred by the node.

<a id="Properties"></a>

## Properties

<a id="scope"></a>

### .scope : string

The scope defines what material property is referred by the node.

<a id="Methods"></a>

## Methods

<a id="getCache"></a>

### .getCache( property : string, type : string ) : MaterialReferenceNode

Returns a cached reference node for the given property and type.

**property**

The name of the material property.

**type**

The uniform type of the property.

**Returns:** A material reference node representing the property access.

<a id="getColor"></a>

### .getColor( property : string ) : MaterialReferenceNode.<color>

Returns a color-typed material reference node for the given property name.

**property**

The name of the material property.

**Returns:** A material reference node representing the property access.

<a id="getFloat"></a>

### .getFloat( property : string ) : MaterialReferenceNode.<float>

Returns a float-typed material reference node for the given property name.

**property**

The name of the material property.

**Returns:** A material reference node representing the property access.

<a id="getTexture"></a>

### .getTexture( property : string ) : MaterialReferenceNode

Returns a texture-typed material reference node for the given property name.

**property**

The name of the material property.

**Returns:** A material reference node representing the property access.

<a id="setup"></a>

### .setup( builder : NodeBuilder ) : Node

The node setup is done depending on the selected scope. Multiple material properties might be grouped into a single node composition if they logically belong together.

**builder**

The current node builder.

**Overrides:** [Node#setup](Node.md#setup)

**Returns:** The node representing the selected scope.

<a id="Source"></a>

## Source

[src/nodes/accessors/MaterialNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/accessors/MaterialNode.js)
