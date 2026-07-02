# Examples

## Disable Global Search and Sorting

```js
new DogTable("#app", {
  data,
  columns,
  searchable: false,
  sortable: false,
}).init();
```

These options default to `true`. Per-column `searchable: false` and
`sortable: false` remain available when the global features are enabled.

## Filters and Views

```js
const table = new DogTable("#app", {
  data,
  columns,
  filterRow: true,
  persistence: "local",
  urlState: true,
}).init();

table.setFilters({ status: "active" });
table.saveView("active");
table.clearFilters();
table.loadView("active");
```

## Layout Controls

```js
new DogTable("#app", {
  data,
  columns,
  stickyHeader: true,
  stickyColumns: ["id"],
  resizableColumns: true,
  columnReorder: true,
}).init();
```

## Mutations

```js
table.addRow({ id: 10, name: "New row" });
table.updateRow(10, { status: "active" });
table.removeRow(10);
```

## Events

```js
const off = table.on("state:change", ({ state, processed }) => {
  console.log(state.currentPage, processed.totalItems);
});

off();
```
