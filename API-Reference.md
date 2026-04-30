# API Reference

## Constructor

```js
const table = new DogTable(container, options);
```

- `container`: a DOM element or selector string
- `options`: Dog Table configuration object

The constructor throws when the container cannot be found.

`DataTable` is still exported as a backward-compatible alias.

Internal implementation is now modular, but the public API below remains the supported integration surface.

## Public Methods

- `init()`: render the table, bind events, initialize plugins, and return the table instance
- `setData(data)`: replace the current rows and re-render
- `setColumns(columns)`: replace column definitions and re-render
- `setSearch(query)`: update the search query
- `clearSearch()`: clear the search query
- `openCreateModal()`: open the built-in create modal
- `setPage(pageNumber)`: go to a page
- `setPageSize(pageSize)`: change page size
- `setSort(sortKey, direction)`: set sorting programmatically
- `clearSort()`: remove active sorting
- `setLanguage(language)`: update UI copy dynamically
- `toggleRowDetail(rowId)`: toggle one detail row
- `expandRowDetail(rowId)`: expand one detail row
- `collapseRowDetail(rowId)`: collapse one detail row
- `getSelectedData()`: return selected rows
- `selectAll(checked)`: select or unselect all visible rows
- `toggleRowSelection(rowId, checked)`: toggle a specific row selection
- `toggleColumnVisibility(key, visible)`: show or hide a column
- `exportCSV(filename?)`: export current data to CSV
- `setTheme(theme, classNames?)`: swap the active theme mapping
- `getProcessedData()`: return filtered, sorted, and paginated data metadata
- `getState()`: return a shallow snapshot of internal state
- `reset()`: clear search and sorting, then return to page `1`
- `destroy()`: remove listeners, clean plugin state, and clear the container

## Typical Lifecycle

1. Construct a `DogTable`.
2. Call `init()`.
3. Let user interactions or public methods update state.
4. Call `destroy()` when the table is no longer needed.

## Notes on Returned Data

- `getSelectedData()` returns the currently selected row objects.
- `getProcessedData()` is useful for debugging, exports, and custom UI.
- `getState()` exposes internal state like page, sorting, search query, loading status, and selected rows.

## Common Examples

### Programmatic Search

```js
table.setSearch("mochi");
```

### Programmatic Sorting

```js
table.setSort("age", "desc");
```

### Changing Language at Runtime

```js
table.setLanguage({
  search: "Cari",
  next: "Selanjutnya",
  previous: "Sebelumnya",
});
```

### Exporting CSV

```js
table.exportCSV("dogs.csv");
```

### Toggling a Hidden Column

```js
table.toggleColumnVisibility("status", true);
```
