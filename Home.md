# Dog Table Wiki

Dog Table is a lightweight vanilla JavaScript data table library for local and remote data workflows. It is designed for projects that want rich table behavior without adopting a framework-specific grid component.

Use this wiki for the full documentation set. The repository [`README.md`](../README.md) stays intentionally short so first-time visitors can understand the package and get started quickly.

Current constructor: `new DogTable(container, options)`. Legacy `DataTable` remains as a compatibility alias.

## What Dog Table Covers

- Local data tables with sorting, filtering, and pagination
- Remote data loading with abortable requests
- Inline editing with optional remote update sync
- Built-in create workflow with modal UI
- Group headers and expandable row details
- Selection, CSV export, and state persistence
- Localization, theme presets, and formatter helpers
- Auto-refresh for remote tables with live status feedback

## Start Here

- Latest site docs: [../docs.html](../docs.html)
- Legacy v1 docs: [../docs-v1.html](../docs-v1.html)
- Query cache guide: [../query-cache.html](../query-cache.html)

- [Getting Started](./Getting-Started.md)
- [Configuration Reference](./Configuration-Reference.md)
- [API Reference](./API-Reference.md)
- [Guides and Examples](./Guides-and-Examples.md)
- [FAQ and Troubleshooting](./FAQ-and-Troubleshooting.md)
- [Architecture](./Architecture.md)
- [Contributing](./Contributing.md)

## Package Entry Points

- `dog-table` -> `dist/data-table.js`
- `dog-table/min` -> `dist/data-table.min.js`
- `dog-table/css` -> `dist/data-table.css`
- `dog-table/css/min` -> `dist/data-table.min.css`
- `dog-table/locale/*` -> `dist/locale/*.js`
- `dog-table/plugin/*` -> `dist/plugin/*.js`
- `dog-table/utils` -> `dist/utils/index.js`

## Demo Links

- Demo gallery: [index.html](../index.html)
- Hosted site: https://arrahmaan17.github.io/dog-table/
- Basic example: [demo/basic.html](../demo/basic.html)
- Remote example: [demo/remote.html](../demo/remote.html)
- Grouping and detail rows: [demo/grouping-detail.html](../demo/grouping-detail.html)
- Inline editing: [demo/inline-editing.html](../demo/inline-editing.html)
- Live sync: [demo/live-sync.html](../demo/live-sync.html)
- Pagination guard and cache check: [demo/pagination-guard.html](../demo/pagination-guard.html)

## Source Layout

```text
src/
├─ data-table.js
├─ data-table.css
├─ core/
│  ├─ DogTable.js
│  ├─ TableState.js
│  ├─ DataEngine.js
│  ├─ EventBinder.js
│  ├─ data-fetcher.js
│  ├─ request.js
│  └─ theme-manager.js
├─ data/
│  └─ RemoteAdapter.js
├─ renderers/
│  ├─ MetaRenderer.js
│  ├─ PaginationRenderer.js
│  └─ TableRenderer.js
├─ plugin/
│  ├─ PluginManager.js
│  └─ ...
├─ locale/
└─ utils/
   └─ index.js
```

Build output is written to `dist/`. Generated minified files are not kept in `src/`.
