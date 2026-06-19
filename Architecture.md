# Architecture

## Overview

Dog Table keeps the public entry surface small while splitting responsibilities into focused modules. The public entry file `src/data-table.js` now re-exports the main controller from `src/core/DogTable.js`.

## Main Parts

- `src/data-table.js`: public entry point
- `src/core/DogTable.js`: main orchestrator and public API
- `src/core/TableState.js`: state ownership, setters, and pagination constraints
- `src/core/DataEngine.js`: filtering, sorting, pagination slicing, grouping, and cache management
- `src/core/EventBinder.js`: DOM event registration and teardown
- `src/core/data-fetcher.js`: remote loading, query construction, abort handling, and response mapping
- `src/data/RemoteAdapter.js`: fetch adapter used by the controller
- `src/renderers/TableRenderer.js`: structure, header, and body rendering
- `src/renderers/PaginationRenderer.js`: pagination UI rendering
- `src/renderers/MetaRenderer.js`: loading, error, meta, and toast rendering
- `src/core/request.js`: shared request helpers for authenticated fetch, create, and update flows
- `src/core/theme-manager.js`: theme presets and class map merging
- `src/plugin/PluginManager.js`: plugin bootstrap and runtime lifecycle
- `src/plugin/`: focused feature modules such as persistence, selection, export, formatting, editing, live sync, and create workflows
- `src/locale/`: bundled translation objects
- `src/utils/index.js`: small utilities such as escaping and debouncing

## Rendering Flow

1. `DogTable` is constructed with a container and options.
2. `TableState`, `DataEngine`, renderers, `EventBinder`, `RemoteAdapter`, and `PluginManager` are initialized.
3. `init()` renders the base structure and binds DOM events.
4. Plugins initialize their own optional behavior.
5. `update()` fetches remote data when needed, recalculates processed data, then delegates UI output to the renderer layer.
6. Multiple `update()` calls in the same frame share one scheduled render promise. If any queued update requires a remote fetch, the batched render keeps fetch enabled.

## Data Flow

- Local mode reads from `options.data`.
- `TableState` owns mutable state such as page, search, sort, loading, and error.
- `DataEngine` applies filtering, sorting, pagination slicing, and grouping without touching DOM.
- `DataEngine` memoizes display-row wrappers against the current displayed row slice and grouping inputs. This keeps page changes correct while avoiding repeated wrapper creation when the displayed rows are unchanged.
- Remote mode uses `RemoteAdapter`, which wraps `DataFetcher`, aliases identical datasets in memory, and preserves pagination independently per query key.
- Remote requests are deduplicated by request URL while in flight. Identical requests share the same promise; different requests can supersede stale work through the fetch abort path.
- Formatting, row detail rendering, selection UI, and pagination UI are applied only in the renderer layer.
- `TableRenderer` keeps keyed DOM nodes for group rows, data rows, and detail rows. It updates unchanged row order in place and falls back to a fragment rebuild when order or expansion state changes.
- `VirtualScroller` is opt-in through `virtualScroll`; when enabled, `DogTable.renderBody()` delegates the processed display rows to a viewport renderer instead of the normal keyed body renderer.
- `DataEngine` can use the opt-in `dataWorker` path for eligible large local datasets. The worker returns row indexes so the main thread keeps original row object references.
- `lazyColumns` applies browser-native lazy painting hints to header/body cells for wide tables without changing the column API.
- `DogTable` maintains internal `Map` caches for column lookup and row-id lookup, reducing repeated linear scans in sort, visibility, and inline-edit flows.

## Controller Flow

The intended control flow after the Phase 1 refactor is:

```js
await controller.update();
// -> remote adapter fetches when needed
// -> data engine processes current state
// -> renderers paint header/body/meta/pagination
```

## Plugin Model

Plugins are attached during `DogTable` construction through `PluginManager` and activated only when relevant options are present. This keeps the top-level API simple without pushing every feature into one monolithic file.

Notable plugin responsibilities:

- Persistence: state restore and save
- Selection: checkbox selection state
- Export: CSV generation
- Formatter: `Intl`-based value formatting
- Editor: inline editing and optional remote sync
- Live: polling, adaptive backoff, and status UI
- Create: modal form workflow and record creation

## Build Model

- Source code lives in `src/`
- Build output is written to `dist/`
- Minified assets are generated during the build and are not committed in `src/`

This keeps source files readable while still publishing browser-friendly artifacts.
