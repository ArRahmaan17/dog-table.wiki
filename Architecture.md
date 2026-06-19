# Architecture

The current source is split by responsibility:

* `src/data-table.js` exports `DogTable` and the `DataTable` alias.
* `src/core/DogTable.js` owns the public API, update loop, event API, row mutations, fetch coordination, and plugin registration entry point.
* `src/core/TableState.js` owns normalized state, page constraints, filters, visibility, widths, order, views, cursors, and snapshots.
* `src/core/DataEngine.js` performs local search, structured filters, sort, grouping, pagination, and aggregate computation.
* `src/core/EventBinder.js` binds delegated DOM events for search, filters, pagination, editing, create modal, resizing, and reordering.
* `src/data/RemoteAdapter.js` and `src/core/data-fetcher.js` build remote requests, dedupe in-flight requests, cache query metadata, and map responses.
* `src/renderers/` renders table structure, rows, loading/error/meta UI, pagination, and aggregate footers.
* `src/plugin/` contains built-in persistence, selection, export, formatting, editing, live sync, create, URL state, and plugin bootstrap code.

The update loop is rAF-batched. Remote updates fetch first unless `skipFetch` is passed, then processed data is rendered, persistence is saved, runtime UI plugins are refreshed, hooks run, and `state:change` is emitted.
