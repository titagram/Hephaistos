> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/SubgroupFunctionNode.html.md) · [API online](https://threejs.org/docs/pages/SubgroupFunctionNode.html)

*Inheritance: EventDispatcher → Node →*

<a id="SubgroupFunctionNode"></a>

# SubgroupFunctionNode

This class represents a set of built in WGSL shader functions that sync synchronously execute an operation across a subgroup, or 'warp', of compute or fragment shader invocations within a workgroup. Typically, these functions will synchronously execute an operation using data from all active invocations within the subgroup, then broadcast that result to all active invocations. In other graphics APIs, subgroup functions are also referred to as wave intrinsics (DirectX/HLSL) or warp intrinsics (CUDA).

<a id="Constructor"></a>

## Constructor

### new SubgroupFunctionNode( method : string, aNode : Node, bNode : Node )

Constructs a new function node.

**method**

The subgroup/wave intrinsic method to construct.

**aNode**

The method's first argument.

Default is `null`.

**bNode**

The method's second argument.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="aNode"></a>

### .aNode : Node

The method's first argument.

<a id="bNode"></a>

### .bNode : Node

The method's second argument.

<a id="method"></a>

### .method : string

The subgroup/wave intrinsic method to construct.

<a id="Source"></a>

## Source

[src/nodes/gpgpu/SubgroupFunctionNode.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/gpgpu/SubgroupFunctionNode.js)
