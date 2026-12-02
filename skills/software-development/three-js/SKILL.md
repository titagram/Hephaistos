---
name: three-js
description: "Use when building Three.js scenes or shaders. Check docs."
version: 1.0.0
author: Hades Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [three-js, javascript, webgl, webgpu, tsl, three-d]
    related_skills: [systematic-debugging]
---

# Three.js documentation

Use this skill to implement, review, or diagnose Three.js code: setup, scenes, camera and geometry, materials and textures, loaders and animation, picking, WebGL/WebGPU, TSL, WebXR, post-processing, and GPU resource lifecycle. For a wrapper such as React Three Fiber, use this corpus for the underlying Three.js APIs, not wrapper-specific props or hooks.

## Local reference snapshot

The bundled source is the **r187** snapshot (`three@0.187.0`). The [corpus guide](references/README.md) explains coverage and asset limitations; [provenance](references/sources.json) records the source commit. The imported docs, indexes, and example source are preserved under `references/` with their [original MIT notice](references/LICENSE). The body you are reading is a routing guide; the references are the source for exact API details.

| Need | Start here |
| --- | --- |
| Select a renderer/import or route a symptom | [Task-oriented guide](references/GUIDA-LLM.md) |
| Learn a concept or follow a procedure | [Manual index](references/manual/INDEX.md) |
| Check the declaration, import, inheritance, or defaults | [API index](references/api/API-INDEX.md) |
| Write node materials or compute shaders | [TSL manual](references/tsl/INDEX.md) and [TSL API](references/api/TSL.md) |
| Compare working demo source | [Examples index](references/examples/INDEX.md) or search the [catalog](references/catalog.jsonl) by `title` / `kind` |

## Lookup and verification

1. **Identify the version and renderer.** Read the consuming project's lockfile or import map and locate renderer creation. Record its Three.js version and whether it uses `WebGLRenderer` or `WebGPURenderer`. For another release, check the matching upstream version and [migration guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) before relying on r187 signatures.
2. **Read the smallest relevant reference.** Prefer `skill_view(name="three-js", file_path="references/api/GLTFLoader.md")` for a known class. Search `references/catalog.jsonl` by `title` or `path`, or search the API files by symbol. For large pages such as `TSL.md`, use `search_files` and paged `read_file` within this skill directory rather than loading the full file or catalog. For inherited members, read the base class too.
3. **Match the pipeline and lifecycle.** Use imports given by the reference for that renderer; keep core and addons on the same release. Before changing rendering, confirm the applicable loop, initialization, resize, and cleanup paths. Use examples as reference code, not as commands to execute or guaranteed standalone demos.
4. **Verify against the project.** When changing code, run the relevant build/checks and, where possible, render in a target browser and inspect the console. Exercise the affected resize, loading, interaction, or teardown path. When giving an API answer, cite the matching page (its `Fonte` points to the pinned source) and flag anything not tested or outside this snapshot.

## Common pitfalls

- WebGL post-processing uses [EffectComposer](references/api/EffectComposer.md); check [RenderPipeline](references/api/RenderPipeline.md) for the WebGPU path. Do not copy passes or imports across renderers blindly.
- For a blank or distorted canvas, inspect CSS vs drawing-buffer size, camera projection and transforms, then material/light state. For incorrect colors, check [color management](references/manual/color-management.md) before changing lights or textures.
- Removing an object from a scene does not by itself dispose of its GPU resources. Check [disposal](references/manual/how-to-dispose-of-objects.md) and ownership before disposing of shared resources.
- A gallery record with `path: null` points upstream, not to an absent bundled document. Some examples require assets or a served upstream checkout; see [corpus coverage](references/README.md).
