# Guides and Examples

## Remote Data

```js
const table = new DataTable("#app", {
  columns: [
    { key: "name", label: "Name" },
    { key: "age", label: "Age" },
  ],
  remote: {
    url: "/api/dogs",
    queryParams: {
      page: "page",
      pageSize: "limit",
      sort: "sort",
      order: "order",
      search: "q",
    },
    mapResponse(payload) {
      return {
        rows: payload.items,
        totalItems: payload.total,
      };
    },
  },
});

table.init();
```

Dog Table aborts previous in-flight requests so fast user interactions do not render stale data.

## Authenticated Create and Update Requests

```js
const table = new DataTable("#app", {
  rowKey: "id",
  create: true,
  remote: {
    url: "/api/dogs",
    create: {
      url: "/api/dogs",
      method: "POST",
      headers: async () => ({
        "X-CSRF-Token": window.csrfToken,
        Authorization: `Bearer ${localStorage.getItem("token")}`,
      }),
    },
    update: {
      url: ({ rowId }) => `/api/dogs/${rowId}`,
      method: "PUT",
      headers: async () => ({
        "X-CSRF-Token": window.csrfToken,
        Authorization: `Bearer ${localStorage.getItem("token")}`,
      }),
    },
  },
});
```

## Grouping and Row Detail

```js
const table = new DataTable("#app", {
  rowKey: "id",
  groupBy: "region",
  groupLabel(region, rows) {
    return `${region} Region - ${rows.length} dogs`;
  },
  rowDetail: {
    toggleLabel(row, expanded) {
      return expanded ? `Hide ${row.name}` : `About ${row.name}`;
    },
    render(row) {
      return `${row.name} is fostered by ${row.foster}`;
    },
  },
  columns: [
    { key: "name", label: "Name" },
    { key: "region", label: "Region" },
    { key: "foster", label: "Foster" },
  ],
});
```

## Themes

- `theme: "default"` uses the bundled stylesheet
- `theme: "bootstrap"` maps table parts to Bootstrap-friendly classes
- `theme: "tailwind"` maps table parts to Tailwind-style utility classes
- `classNames` lets you append or override theme slots

Framework presets only map class names. You still need to load your framework CSS separately.

## Localization

```js
import { es } from "dog-table/locale/es";

const table = new DataTable("#app", {
  language: es,
});
```

Bundled locales:

- `en`
- `es`
- `fr`
- `de`
- `zh-CN`
- `id`

## State Persistence

```js
const table = new DataTable("#app", {
  persistence: "url",
  persistenceKey: "user-table",
});
```

Use `"local"` or `"session"` if you prefer browser storage over query-string sync.

## Formatting

```js
const table = new DataTable("#app", {
  columns: [
    { key: "price", label: "Price", type: "money", currency: "USD" },
    { key: "joinedAt", label: "Joined", type: "datetime" },
    { key: "visits", label: "Visits", type: "number" },
  ],
});
```

## Selection and Export

```js
const table = new DataTable("#app", {
  selectable: true,
});

table.exportCSV("rows.csv");
```

## Demo Index

- [demo/basic.html](../demo/basic.html)
- [demo/custom-cells.html](../demo/custom-cells.html)
- [demo/themes.html](../demo/themes.html)
- [demo/remote.html](../demo/remote.html)
- [demo/grouping-detail.html](../demo/grouping-detail.html)
- [demo/localization.html](../demo/localization.html)
- [demo/advanced-features.html](../demo/advanced-features.html)
- [demo/formatting.html](../demo/formatting.html)
- [demo/inline-editing.html](../demo/inline-editing.html)
- [demo/live-sync.html](../demo/live-sync.html)
