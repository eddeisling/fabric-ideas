# Microfrontend Viewer

## Summary

Each microfrontend should have a **dedicated viewer** — a built and deployed app that describes that specific MFE.

## Idea

- Each MFE gets its own **viewer app** built and deployed alongside it
- The viewer shows: what the MFE depends on, what packages it uses, bundle anatomy, exposed modules, required properties, extensions it registers
- Define a **standard metadata contract** that each MFE exposes at build time, and a viewer that consumes it
- Built automatically as part of the MFE build/deploy pipeline
- Optionally, a **shared dashboard** could aggregate viewers across all MFEs — dependency graph, impact analysis, version overview
