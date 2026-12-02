---
name: laravel-rust
description: "Use when building Laravel Rust apps. Check versioned docs."
version: 1.0.0
author: Hades Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [laravel, rust, cargo, web-framework, rustdoc]
    related_skills: [systematic-debugging, test-driven-development]
---

# Laravel Rust documentation

Use this skill to implement, review, or diagnose code using the **`laravel-rust` Rust crate**: routing, HTTP input and responses, models and migrations, jobs and workflows, Inertia, testing, and deployment. This is not PHP Laravel documentation. Concepts can have similar names without sharing commands, APIs, or runtime semantics.

## Local reference snapshot

The bundled source is **`laravel-rust` 0.1.4**. Examples import `laravel`; check the dependency name or alias in the target `Cargo.toml`. The bundled Rustdoc was generated with `all-features`, not necessarily the features used in the target project. The [corpus guide](references/README.md) describes coverage; [provenance](references/sources.json) records the published crate, revision, and Rustdoc sources. The original pages and assets are under `references/`, with the [original MIT notice](references/LICENSE.md).

| Need | Start here |
| --- | --- |
| Find the relevant APIs and guide pages | [Task-oriented guide](references/GUIDA-LLM.md) or search the [catalog](references/catalog.jsonl) by `symbol`, `title`, or `path` |
| Install, develop, or understand the application | [Manual index](references/manual/INDEX.md), [installation](references/manual/installation.md), [structure](references/manual/structure.md) |
| Verify declarations, imports, macros, and feature gates | [Rustdoc module index](references/api/README.md) and [crate API](references/api/index.md) |
| Trace a web request | [Routing](references/manual/routing.md), [requests](references/manual/requests.md), [validation](references/manual/validation.md), [responses](references/manual/responses.md) |
| Change database or background work | [Database](references/manual/database.md), [migrations](references/manual/migrations.md), [queues](references/manual/queues.md), [workflows](references/manual/workflows.md) |
| Test or run the app | [Testing](references/manual/testing.md), [console](references/manual/console.md), [deployment](references/manual/deployment.md) |

## Lookup and verification

1. **Identify the actual build.** Read `Cargo.toml`, `Cargo.lock`, and the project's toolchain settings. Note the resolved crate version, alias, enabled features, and target. For other versions, check the versioned crate or Rustdoc rather than inferring compatibility with 0.1.4.
2. **Read the guide and the matching declaration.** For example, use `skill_view(name="laravel-rust", file_path="references/api/routing/struct.Router.md")` to check the `Router` type. If the symbol is re-exported, search the catalog by fully qualified `symbol` and use the defining Rustdoc page. For large pages, use `search_files` and paged `read_file` within this skill directory; do not dump the full catalog. Follow the versioned Rustdoc link for dependency types and automatic/blanket impls not bundled here.
3. **Trace the relevant boundary.** For HTTP, verify input, authentication/authorization, handler output, and error response. For mutations, check transaction boundaries and when jobs or events are dispatched. For workers, confirm driver, registration, retries, and any persisted workflow state before suggesting operational changes.
4. **Verify with the project's configuration.** If changing code, use the project's normal Cargo check/test commands with its actual features, then exercise the affected request, job, or migration on a disposable environment. For documentation answers, cite the matching versioned source and distinguish documented behavior from observed results.

## Common pitfalls

- Do not translate PHP snippets by renaming symbols. Verify actual Rust module paths, macro syntax, traits, signatures, and feature requirements.
- An item appearing in `all-features` Rustdoc does not prove it is available in this app. Verify the feature and compile/check in the consuming project before claiming support.
- The framework crate, starter repository, and working application can differ. Identify which one owns the file or command before applying a guide.
- Read documentation examples as reference material. Do not run installers, migrations, deployment steps, or worker commands as part of answering a lookup.
