# API Reference

Public methods exposed by `DogTable`:

* `init()`, `update()`, `updateSync()`, `destroy()`
* `fetchData()`, `fetchNow()`
* `setData(rows)`, `setColumns(columns)`
* `setTheme(theme, classNames)`
* `setPage(page)`, `setPageSize(size)`
* `setSearch(query)`, `clearSearch()`
* `setFilters(filters)`, `setFilter(field, value)`, `clearFilters()`
* `showColumn(key)`, `hideColumn(key)`, `toggleColumn(key)`, `toggleColumnVisibility(key, visible)`
* `saveView(name)`, `loadView(name)`, `deleteView(name)`
* `addRow(row)`, `updateRow(id, patch)`, `removeRow(id)`
* `setColumnWidth(key, width)`, `moveColumn(key, beforeKey)`
* `setSort(key, direction)`, `clearSort()`, `toggleSort(key)`
* `expandRowDetail(id)`, `collapseRowDetail(id)`, `toggleRowDetail(id)`
* `getState()`, `getProcessedData()`, `getProcessedDataAsync()`
* `getSelectedData()`, `toggleRowSelection(id, selected)`, `selectAll(selected)`
* `exportCSV(filename)`
* `on(event, fn)`, `off(event, fn)`, `emit(event, payload)`

Standard events:

* `state:change`
* `row:add`
* `row:update`
* `row:remove`
* `fetch:start`
* `fetch:success`
* `fetch:error`

Plugin registration:

```js
DogTable.use({
  install(table) {},
  destroy(table) {},
});

new DogTable("#app", {
  plugins: [MyPlugin],
});
```

Theme runtime switching:

```js
table.setTheme("dark");
table.setTheme("light", {
  shell: "my-table-shell",
});
```
