# Core + Plugin System

## Summary

Cyber Fabric should ship a minimal **core** extended through a **plugin architecture**. The core and each plugin are **separate packages** — companies install only what they need.

## Idea

The platform is split into:

- **Core** — the essential runtime every Fabric app needs (state management, plugin runner, API layer). Ships as a small set of packages.
- **Plugins** — optional features registered via `.use()`. Each plugin is its own package (`@fabric/plugin-mocks`, `@fabric/plugin-microfrontends`, `@fabric/plugin-themes`, etc.), installed and versioned independently.
```ts
import { createFabric } from '@fabric/core'
import { microfrontends } from '@fabric/plugin-microfrontends'
import { mocks } from '@fabric/plugin-mocks'

const app = createFabric()
  .use(microfrontends())
  .use(mocks())
  .build()
```

Companies can:
1. Run core + pick from shared plugins (microfrontends, mocks, themes, etc.)
2. Create in-house plugins for company-specific needs using the same plugin contract

## Why

- HAI3 already implements this pattern internally, but all plugins live inside `@hai3/framework` as a single package. Extracting them into separate packages makes adoption à la carte.
- Companies adopting Fabric currently face an all-or-nothing choice. Separate packages let them start small and add capabilities incrementally.
- Independent versioning per plugin reduces upgrade risk.

## Key principle

**Core is thin, plugins are where the features live.** The microfrontend system, mock infrastructure, theming, layout — these are all plugins. Core only provides the plugin runner, state bus, and API layer.