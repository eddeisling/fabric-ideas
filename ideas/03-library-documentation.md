# Library Documentation Package

## Summary

Cyber Fabric should include a **library documentation package** — a Vite plugin that generates structured Markdown documentation from source code and bundles it with the package at build time.

## Idea

- Runs at **build time** as a Vite plugin
- Authors write `.md` files with **placeholder syntax** (e.g., `[@component](./Button.vue)`, `[@function.name](./utils.ts)`) that get expanded into generated API docs
- **Extracts TypeScript metadata** — types, function signatures, JSDoc, Vue component props/slots/events
- **Emits** processed `.md` files + a `documentation-structure.json` manifest into the package dist
- Documentation ships **alongside the package** — always in sync with the code version

We already have a mature, production-used implementation that can be contributed to Fabric as a starting point.
