> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StructTypeNode.html.md) · [API online](https://threejs.org/docs/pages/StructTypeNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="StructTypeNode"></a>

# StructTypeNode

Represents a struct type node in the node-based system. This class is used to define and manage the layout and types of struct members. It extends the base Node class and provides methods to get the length of the struct, retrieve member types, and generate the struct type for a builder.

<a id="Constructor"></a>

## Constructor

### new StructTypeNode( membersLayout : Object, name : string )

Creates an instance of StructTypeNode.

**membersLayout**

The layout of the members for the struct.

**name**

The optional name of the struct.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isStructTypeNode"></a>

### .isStructTypeNode : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="membersLayout"></a>

### .membersLayout : Array.<{name: string, type: string, atomic: boolean}>

The layout of the members for the struct

<a id="name"></a>

### .name : string

The name of the struct.

Default is `null`.

**Overrides:** [Node#name](Node.md#name)

<a id="Methods"></a>

## Methods

<a id="getLength"></a>

### .getLength() : number

Returns the length of the struct in 4-byte elements (e.g. float or int components). The length is calculated by summing the lengths of the struct's members, accounting for memory alignment. To get the size in bytes, multiply the returned value by 4.

**Returns:** The length of the struct in 4-byte elements.

<a id="Source"></a>

## Source

[src/nodes/core/StructTypeNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/StructTypeNode.js)
