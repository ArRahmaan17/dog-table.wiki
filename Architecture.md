# Architecture

## Overview

Dog Table keeps the public entry surface small while splitting responsibilities into focused modules. The library centers around the `DataTable` class in `src/data-table.js`, which coordinates rendering, state transitions, remote loading, themes, and plugins.

## Main Parts

- `src/data-table.js`: main class, rendering pipeline, state management, event binding, and public API
- `src/core/data-fetcher.js`: remote loading, query construction, abort handling, and response mapping
- `src/core/request.js`: shared request helpers for authenticated fetch, create, and update flows
- `src/core/theme-manager.js`: theme presets and class map merging
- `src/plugin/`: focused feature modules such as persistence, selection, export, formatting, editing, live sync, and create workflows
- `src/locale/`: bundled translation objects
- `src/utils/index.js`: small utilities such as escaping and debouncing

## Rendering Flow

1. `DataTable` is constructed with a container and options.
2. `init()` renders the base structure and binds DOM events.
3. Plugins initialize their own optional behavior.
4. `update()` recalculates the processed state.
5. The table renders headers, body rows, loading states, errors, and pagination.

## Data Flow

- Local mode reads from `options.data`.
- Remote mode uses `DataFetcher`, which builds a URL from current table state.
- New remote responses update `rawData` and `totalItems`.
- Formatting, grouping, row detail, and pagination are applied before final rendering.

## Plugin Model

Plugins are attached during `DataTable` construction and activated only when relevant options are present. This keeps the top-level API simple without pushing every feature into one monolithic file.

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
