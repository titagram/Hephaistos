> Three.js r187 · Core / Nodes · [Fonte Markdown](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/docs/pages/StackTrace.html.md) · [API online](https://threejs.org/docs/pages/StackTrace.html)

<a id="StackTrace"></a>

# StackTrace

Class representing a stack trace for debugging purposes.

<a id="Constructor"></a>

## Constructor

### new StackTrace( stackMessage : Error | string | null )

Creates a StackTrace instance by capturing and filtering the current stack trace.

**stackMessage**

An optional stack trace to use instead of capturing a new one.

Default is `null`.

<a id="Properties"></a>

## Properties

<a id="isStackTrace"></a>

### .isStackTrace : boolean (readonly)

This flag can be used for type testing.

Default is `true`.

<a id="stack"></a>

### .stack : Array.<{fn: string, file: string, line: number, column: number}>

The stack trace.

<a id="Methods"></a>

## Methods

<a id="getError"></a>

### .getError( message : string ) : string

Returns the full error message including the stack trace.

**message**

The error message.

**Returns:** The full error message with stack trace.

<a id="getLocation"></a>

### .getLocation() : string

Returns a formatted location string of the top stack frame.

**Returns:** The formatted stack trace message.

<a id="Source"></a>

## Source

[src/nodes/core/StackTrace.js](https://github.com/mrdoob/three.js/blob/7e89746a687bb88271253698fa108b1dd59825d0/src/nodes/core/StackTrace.js)
