# Asset Standards Validator

Validates and enforces asset naming, folder structure, and quality standards in Unreal Engine 5. Catches bad assets before they reach the project or the pipeline.

Inspired by [Allar's UE5 Style Guide](https://github.com/Allar/ue5-style-guide).

## Quick access

- [Getting Started](Getting-Started) — Install the plugin and run your first validation in under 5 minutes.
- [Workflows](Workflows) — Usage patterns for indie devs, small teams, and full studio pipelines.
- [Validators Reference](Validators-Reference) — All rules, what they check, defaults, and config properties.
- [Auto-fix Guide](Auto-fix-Guide) — What gets fixed automatically and what you need to fix manually.
- [Configuration](Configuration) — DataAsset setup, GlobalSettings reference, per-project config.
- [Reports](Reports) — Export audit results as CSV, JSON, or HTML for leads, QA, and CI pipelines.
- [FAQ](FAQ) — Answers to common questions and how to disable specific rules.

## What it does

- **Naming Convention** — prefix, suffix, spaces, junk names, non-ASCII
- **Folder Structure** — wrong location, bad path format, Developers/ check
- **Texture** — power-of-two, max size, sRGB, compression, LOD group
- **Blueprint** — variable naming, bool prefix, tooltips, compilation errors
- **Static Mesh** — collision, LOD count, Nanite policy
- **Asset Health** — stale redirectors

Auto-fix available for: renames, folder moves, texture property corrections.

The plugin ships with **300+ automated tests** covering all validators and auto-fix paths, run on every build across all supported UE versions.
