# Configuration Reference

Core options are defined in `src/core/DogTable.js`.

| Option | Purpose |
| --- | --- |
| `data` | Local row array copied into table state. |
| `columns` | Column definitions with `key` or `accessor`, labels, renderers, formatting, filters, create/edit metadata, `hidden`, and width. |
| `pagination`, `pageSize` | Pagination control. `pagination: false` renders the full current dataset. |
| `searchable`, `searchDebounce` | Global search toolbar and debounce timing. |
| `filterRow`, `filterDebounce` | Header filter controls backed by `setFilters()`. |
| `theme`, `classNames` | Built-in `light`, `dark`, `default`, `bootstrap`, and `tailwind` presets plus class-name overrides. |
| `remote` | Remote fetch config, mapped responses, page or cursor pagination, create, and update. |
| `persistence`, `persistenceKey` | Local/session/URL persistence for serializable state. |
| `urlState` | Readable query string sync for search, page, pageSize, sort, filters, and hidden columns. |
| `stickyHeader`, `stickyColumns` | CSS sticky header and left column behavior. |
| `resizableColumns`, `columnReorder` | Header resizing and drag reorder. |
| `footerAggregates`, `groupAggregates` | Aggregate rendering using `sum`, `avg`, `min`, `max`, and `count`. |
| `optimisticUpdates` | Apply remote create/edit mutations before the request resolves and revert on failure. |
| `plugins` | Per-instance plugin list. |
| `hooks` | Backward-compatible callback hooks. |

Remote cursor pagination:

```js
remote: {
  url: "/api/orders",
  pagination: "cursor",
  cursorParam: "cursor",
  mapResponse(payload) {
    return {
      rows: payload.items,
      nextCursor: payload.nextCursor,
      prevCursor: payload.prevCursor,
      aggregates: payload.aggregates,
    };
  },
}
```

Theme selection:

```js
new DogTable("#app", {
  data,
  columns,
  theme: "dark",
}).init();
```

When `theme` is omitted, Dog Table checks `localStorage` and then `sessionStorage` for `dog-table-theme`, `dogTableTheme`, or `theme`. Supported stored values are `light` and `dark`; an explicit constructor option overrides storage.
