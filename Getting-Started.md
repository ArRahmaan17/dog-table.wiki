# Getting Started

## Installation

```bash
npm install dog-table
```

Dog Table publishes its runtime assets from `dist/`, so package consumers should import from the package entry points rather than from `src/`.

## Bundler Setup

```js
import { DogTable } from "dog-table";
import "dog-table/css";
```

### Minimal Example

```js
const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", age: 3, status: "Ready" },
    { id: 2, name: "Pepper", age: 5, status: "Pending" },
    { id: 3, name: "Boba", age: 2, status: "Fostered" },
  ],
  columns: [
    { key: "name", label: "Name" },
    { key: "age", label: "Age", type: "number" },
    { key: "status", label: "Status" },
  ],
});

table.init();
```

## Browser Module Setup

```html
<link rel="stylesheet" href="https://unpkg.com/dog-table/dist/data-table.css" />
<div id="dogs"></div>
<script type="module">
  import { DogTable } from "https://unpkg.com/dog-table/dist/data-table.js";

  const table = new DogTable("#dogs", {
    data: [
      { id: 1, name: "Mochi", age: 3, status: "Ready" },
      { id: 2, name: "Pepper", age: 5, status: "Pending" },
    ],
    columns: [
      { key: "name", label: "Name" },
      { key: "age", label: "Age" },
      { key: "status", label: "Status" },
    ],
  });

  table.init();
</script>
```

## Five-Minute Setup Checklist

1. Install `dog-table`.
2. Import `DogTable` and the CSS entry point.
3. Create a container element in the DOM.
4. Pass `data` and `columns` into the constructor.
5. Call `init()`.

`DataTable` is still exported for backward compatibility, but new integrations should use `DogTable`.

## First Useful Options

- `pageSize`: change visible rows per page
- `searchable`: hide the built-in search UI when needed
- `initialSort`: apply default sorting on first render
- `theme`: switch between `default`, `bootstrap`, and `tailwind`
- `language`: override built-in UI labels
- `remote`: switch from local data to API-backed loading

## Common Next Steps

- Need API-backed data: see [Guides and Examples](./Guides-and-Examples.md#remote-data)
- Need configuration details: see [Configuration Reference](./Configuration-Reference.md)
- Need public methods: see [API Reference](./API-Reference.md)
- Need example demos: see [Home](./Home.md#demo-links)
