# Examples & API Reference

This page provides 10 comprehensive examples covering all major DogTable features, plus a complete API reference.

## Table of Contents

1. [Basic Local Table](#1-basic-local-table)
2. [Remote Data with API](#2-remote-data-with-api)
3. [Inline Editing](#3-inline-editing)
4. [Create New Records](#4-create-new-records)
5. [Row Selection & CSV Export](#5-row-selection--csv-export)
6. [Data Formatting (Money, Dates, Numbers)](#6-data-formatting-money-dates-numbers)
7. [Grouped Rows](#7-grouped-rows)
8. [Expandable Row Details](#8-expandable-row-details)
9. [State Persistence & Live Sync](#9-state-persistence--live-sync)
10. [Custom Rendering, Sorting & Hooks](#10-custom-rendering-sorting--hooks)
- [Column Options Reference](#column-options-reference)
- [Public API Methods](#public-api-methods)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Localization](#localization)
- [Themes](#themes)
- [Utility Functions](#utility-functions)

---

## 1. Basic Local Table

The simplest setup with local data, search, pagination, and sorting.

```html
<div id="app"></div>

<script type="module">
  import { DogTable } from "dog-table";
  import "dog-table/css";

  const data = [
    { id: 1, name: "Mochi", breed: "Shiba Inu", age: 3, status: "Ready" },
    { id: 2, name: "Pepper", breed: "Border Collie", age: 5, status: "Pending" },
    { id: 3, name: "Buddy", breed: "Golden Retriever", age: 2, status: "Ready" },
    { id: 4, name: "Luna", breed: "Poodle", age: 4, status: "Adopted" },
    { id: 5, name: "Max", breed: "German Shepherd", age: 6, status: "Pending" },
    { id: 6, name: "Bella", breed: "Labrador", age: 1, status: "Ready" },
  ];

  const table = new DogTable("#app", {
    data,
    columns: [
      { key: "name", label: "Name", sortable: true },
      { key: "breed", label: "Breed", sortable: true },
      { key: "age", label: "Age", type: "number", sortable: true },
      { key: "status", label: "Status" },
    ],
    pageSize: 5,
    searchable: true,
    pagination: true,
  });

  table.init();
</script>
```

**Key options:**
- `data`: Array of objects
- `columns`: Define keys, labels, types, and sortable flags
- `pageSize`: Rows per page (default: 5)
- `searchable`: Enable search input (default: true)
- `pagination`: Enable pagination controls (default: true)

---

## 2. Remote Data with API

Fetch data from a REST API with server-side pagination, sorting, and search.

```js
import { DogTable } from "dog-table";
import "dog-table/css";

const table = new DogTable("#app", {
  remote: {
    url: "https://api.example.com/dogs",
    dataKey: "results",
    totalKey: "count",
    headers: {
      Authorization: "Bearer YOUR_TOKEN",
    },
    queryParams: {
      page: "page",
      pageSize: "limit",
      sort: "sort_by",
      order: "order",
      search: "q",
    },
  },
  columns: [
    { key: "id", label: "ID" },
    { key: "name", label: "Name", sortable: true },
    { key: "breed", label: "Breed", sortable: true },
    { key: "age", label: "Age", type: "number" },
    { key: "status", label: "Status" },
  ],
  pageSize: 10,
});

table.init();
```

**Custom query builder:**

```js
remote: {
  url: "https://api.example.com/dogs",
  buildQuery: (params, state) => {
    return {
      offset: (state.currentPage - 1) * state.pageSize,
      limit: state.pageSize,
      filter: state.searchQuery,
      ordering: state.sortKey
        ? `${state.sortDirection === "desc" ? "-" : ""}${state.sortKey}`
        : "",
    };
  },
  mapResponse: (payload, state) => {
    return {
      rows: payload.results,
      totalItems: payload.total_count,
    };
  },
}
```

---

## 3. Inline Editing

Click any cell to edit. Supports local updates or remote sync via API.

```js
const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", age: 3, status: "Ready" },
    { id: 2, name: "Pepper", age: 5, status: "Pending" },
  ],
  columns: [
    { key: "name", label: "Name", editable: true },
    { key: "age", label: "Age", type: "number", editable: true },
    { key: "status", label: "Status", editable: true },
  ],
  remote: {
    url: "https://api.example.com/dogs",
    update: {
      url: "https://api.example.com/dogs/{id}",
      method: "PUT",
      headers: {
        Authorization: "Bearer YOUR_TOKEN",
      },
      buildBody: (context) => {
        return JSON.stringify({
          [context.field]: context.value,
        });
      },
      mapResponse: (payload) => payload.data,
    },
  },
  hooks: {
    onUpdateSuccess: ({ rowId, field, value, row }) => {
      console.log(`Row ${rowId}: ${field} updated to ${value}`, row);
    },
    onUpdateError: (error) => {
      console.error("Update failed:", error);
    },
  },
});

table.init();
```

**How it works:**
- Set `editable: true` on columns
- Click a cell to edit inline
- Press `Enter` to save, `Escape` to cancel
- If `remote.update` is configured, changes sync to the server
- If local-only, changes update `rawData` in memory

---

## 4. Create New Records

Built-in modal form for adding new rows with validation and remote/local submit.

```js
const table = new DogTable("#app", {
  data: [],
  columns: [
    { key: "name", label: "Name", required: true },
    { key: "breed", label: "Breed", required: true },
    { key: "age", label: "Age", type: "number", required: true },
    {
      key: "status",
      label: "Status",
      inputType: "select",
      options: ["Ready", "Pending", "Adopted"],
      defaultValue: "Ready",
    },
    {
      key: "email",
      label: "Contact Email",
      inputType: "email",
      validate: (value) => {
        if (value && !value.includes("@")) {
          return "Must be a valid email address.";
        }
        return "";
      },
    },
  ],
  create: {
    triggerLabel: "Add Dog",
    title: "Register New Dog",
    description: "Fill in the details to add a new dog to the registry.",
    submitLabel: "Save Dog",
    initialValues: {
      status: "Ready",
    },
    remote: {
      url: "https://api.example.com/dogs",
      method: "POST",
      headers: {
        Authorization: "Bearer YOUR_TOKEN",
      },
      buildBody: (context) => JSON.stringify(context.data),
      mapResponse: (payload) => payload.data,
    },
    refetchAfterSubmit: true,
  },
  hooks: {
    onCreateSuccess: (row) => {
      console.log("Created:", row);
    },
  },
});

table.init();
```

**Column options for create form:**
- `required: true` - Field validation
- `inputType`: `text`, `number`, `email`, `checkbox`, `datetime-local`
- `options`: Array for select dropdowns
- `defaultValue`: Initial value
- `validate(value, context)`: Custom validation function
- `parseInput(value, context)`: Transform input before submit

---

## 5. Row Selection & CSV Export

Multi-row selection with select-all, indeterminate state, and CSV export.

```js
const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", breed: "Shiba Inu", age: 3 },
    { id: 2, name: "Pepper", breed: "Border Collie", age: 5 },
    { id: 3, name: "Buddy", breed: "Golden Retriever", age: 2 },
  ],
  columns: [
    { key: "name", label: "Name" },
    { key: "breed", label: "Breed" },
    { key: "age", label: "Age", type: "number" },
  ],
  selectable: true,
  rowKey: "id",
  hooks: {
    onSelectionChange: (selectedData) => {
      console.log("Selected rows:", selectedData);
      updateBulkActions(selectedData);
    },
  },
});

table.init();

// Get selected data programmatically
function getSelected() {
  const selected = table.getSelectedData();
  console.log(selected);
}

// Export to CSV
function exportData() {
  table.exportCSV("dogs-export.csv");
}

// Bulk delete example
function deleteSelected() {
  const selected = table.getSelectedData();
  const ids = selected.map((row) => row.id);
  console.log("Deleting IDs:", ids);
}
```

**Selection API:**
- `table.getSelectedData()` - Returns array of selected rows
- `table.toggleRowSelection(rowId, isSelected)` - Toggle specific row
- `table.selectAll(isSelected)` - Select/deselect all visible rows
- `rowKey` - Unique identifier for rows (defaults to `id` field)

---

## 6. Data Formatting (Money, Dates, Numbers)

Use built-in formatters with `Intl` API for currency, dates, and numbers.

```js
const table = new DogTable("#app", {
  data: [
    {
      id: 1,
      name: "Mochi",
      price: 1500.50,
      birthDate: "2021-03-15",
      weight: 12.5,
      avatar: "https://example.com/mochi.jpg",
    },
    {
      id: 2,
      name: "Pepper",
      price: 2300,
      birthDate: "2019-07-22",
      weight: 25.3,
      avatar: { src: "https://example.com/pepper.jpg", alt: "Pepper" },
    },
  ],
  columns: [
    {
      key: "avatar",
      label: "Photo",
      type: "image",
      imageWidth: 50,
      imageHeight: 50,
      imageRadius: "8px",
      imageClassName: "dog-avatar",
    },
    { key: "name", label: "Name" },
    {
      key: "price",
      label: "Price",
      type: "currency",
      currency: "USD",
      locale: "en-US",
      formatOptions: {
        minimumFractionDigits: 2,
      },
    },
    {
      key: "birthDate",
      label: "Birth Date",
      type: "date",
      locale: "en-US",
      formatOptions: {
        year: "numeric",
        month: "long",
        day: "numeric",
      },
    },
    {
      key: "weight",
      label: "Weight (kg)",
      type: "number",
      locale: "en-US",
      formatOptions: {
        minimumFractionDigits: 1,
        maximumFractionDigits: 1,
      },
    },
  ],
});

table.init();
```

**Custom formatter function:**

```js
{
  key: "status",
  label: "Status",
  format: (value, row) => {
    const colors = {
      Ready: "green",
      Pending: "orange",
      Adopted: "blue",
    };
    const color = colors[value] || "gray";
    return `<span style="color: ${color}; font-weight: bold;">${value}</span>`;
  },
}
```

**Supported types:**
- `currency` / `money` - Currency formatting
- `date` / `datetime` - Date/time formatting
- `number` - Number formatting
- `image` / `img` / `avatar` / `picture` - Image rendering
- Custom function via `format(value, row)`

---

## 7. Grouped Rows

Group rows by a common field with collapsible group headers.

```js
const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", breed: "Shiba Inu", category: "Small", age: 3 },
    { id: 2, name: "Pepper", breed: "Border Collie", category: "Medium", age: 5 },
    { id: 3, name: "Buddy", breed: "Golden Retriever", category: "Large", age: 2 },
    { id: 4, name: "Luna", breed: "Poodle", category: "Small", age: 4 },
    { id: 5, name: "Max", breed: "German Shepherd", category: "Large", age: 6 },
    { id: 6, name: "Bella", breed: "Labrador", category: "Large", age: 1 },
  ],
  columns: [
    { key: "name", label: "Name" },
    { key: "breed", label: "Breed" },
    { key: "category", label: "Category" },
    { key: "age", label: "Age", type: "number" },
  ],
  groupBy: "category",
  groupLabel: (value, rows) => {
    return `${value} Dogs (${rows.length})`;
  },
  initialSort: {
    key: "category",
    direction: "asc",
  },
});

table.init();
```

**Dynamic groupBy function:**

```js
groupBy: (row) => {
  if (row.age < 2) return "Puppy";
  if (row.age < 5) return "Adult";
  return "Senior";
},
groupLabel: (value, rows) => {
  const emoji = { Puppy: "🐶", Adult: "🐕", Senior: "🦮" }[value] || "";
  return `${emoji} ${value} (${rows.length})`;
},
```

---

## 8. Expandable Row Details

Add expandable detail panels to each row.

```js
const table = new DogTable("#app", {
  data: [
    {
      id: 1,
      name: "Mochi",
      breed: "Shiba Inu",
      age: 3,
      description: "A loyal and spirited Shiba Inu who loves adventures.",
      owner: "John Doe",
      vaccinations: ["Rabies", "Distemper", "Parvovirus"],
    },
    {
      id: 2,
      name: "Pepper",
      breed: "Border Collie",
      age: 5,
      description: "Highly intelligent and energetic herding dog.",
      owner: "Jane Smith",
      vaccinations: ["Rabies", "Distemper"],
    },
  ],
  columns: [
    { key: "name", label: "Name" },
    { key: "breed", label: "Breed" },
    { key: "age", label: "Age", type: "number" },
  ],
  rowDetail: {
    render: (row) => {
      return `
        <div class="dog-details">
          <p><strong>Description:</strong> ${row.description}</p>
          <p><strong>Owner:</strong> ${row.owner}</p>
          <p><strong>Vaccinations:</strong></p>
          <ul>
            ${row.vaccinations.map((v) => `<li>${v}</li>`).join("")}
          </ul>
        </div>
      `;
    },
    toggleLabel: (row, isExpanded) => {
      return isExpanded ? "Hide Details" : "Show Details";
    },
  },
});

table.init();

// Programmatically control detail panels
table.expandRowDetail(1);
table.collapseRowDetail(1);
```

**Row detail API:**
- `rowDetail.render(row)` - Returns HTML string or DOM node
- `rowDetail.toggleLabel(row, isExpanded)` - Custom toggle button text
- `table.toggleRowDetail(rowId)` - Toggle specific row
- `table.expandRowDetail(rowId)` - Expand row
- `table.collapseRowDetail(rowId)` - Collapse row
- Hook: `onRowToggle({ rowId, expanded })`

---

## 9. State Persistence & Live Sync

Persist table state (search, sort, page) and auto-refresh from remote API.

```js
const table = new DogTable("#app", {
  remote: {
    url: "https://api.example.com/dogs",
    dataKey: "results",
    totalKey: "count",
  },
  columns: [
    { key: "name", label: "Name", sortable: true },
    { key: "breed", label: "Breed", sortable: true },
    { key: "age", label: "Age", type: "number" },
    { key: "status", label: "Status" },
  ],

  // Persistence options: "local", "session", or "url"
  persistence: "local",
  persistenceKey: "my-dog-table",

  // Auto-refresh every 5000ms (5 seconds)
  autoRefresh: 5000,

  hooks: {
    onBeforeRefresh: () => {
      console.log("Refreshing data...");
    },
  },
});

table.init();

// Live sync controls
table.live.start();   // Start auto-refresh
table.live.stop();    // Stop auto-refresh
table.live.toggle();  // Toggle auto-refresh
```

**Persistence modes:**
- `"local"` - localStorage (persists across sessions)
- `"session"` - sessionStorage (persists until tab closes)
- `"url"` - URL query parameters (shareable links)

**Live sync features:**
- `autoRefresh: <ms>` - Enable auto-refresh with interval
- Pauses when tab is hidden (visibility API)
- Adaptive backoff: doubles interval when data unchanged (up to 4x base)
- Stops on HTTP 4xx/5xx errors
- Live status button UI in header

---

## 10. Custom Rendering, Sorting & Hooks

Full control over cell rendering, custom sort logic, and lifecycle hooks.

```js
const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", breed: "Shiba Inu", age: 3, score: 85 },
    { id: 2, name: "Pepper", breed: "Border Collie", age: 5, score: 92 },
    { id: 3, name: "Buddy", breed: "Golden Retriever", age: 2, score: 78 },
  ],
  columns: [
    {
      key: "name",
      label: "Name",
      sortable: true,
      render: (value, row) => {
        return `<a href="/dogs/${row.id}" class="dog-link">${value}</a>`;
      },
    },
    {
      key: "breed",
      label: "Breed",
      sortable: true,
      searchable: true,
    },
    {
      key: "age",
      label: "Age",
      sortable: true,
      sortValue: (value, row) => {
        // Custom sort: treat age in dog years (age * 7)
        return value * 7;
      },
      render: (value) => `${value} years`,
    },
    {
      key: "score",
      label: "Score",
      sortable: true,
      render: (value) => {
        const bar = `<div class="progress-bar" style="width: ${value}%"></div>`;
        return `<div class="progress">${bar}<span>${value}%</span></div>`;
      },
    },
  ],

  // Initial sort on load
  initialSort: {
    key: "score",
    direction: "desc",
  },

  // Search debounce (default: 250ms)
  searchDebounce: 300,

  // Theme: "default", "bootstrap", or "tailwind"
  theme: "default",

  // Pagination guardrails
  paginationGuard: {
    maxPage: 50,
    minPageSize: 5,
    maxPageSize: 100,
  },

  // Lifecycle hooks
  hooks: {
    onInit: (state) => {
      console.log("Table initialized", state);
    },
    onUpdate: (processed) => {
      console.log("Table updated", processed);
    },
    onPageChange: (page) => {
      console.log("Page changed to:", page);
    },
    onSortChange: ({ sortKey, sortDirection }) => {
      console.log(`Sorted by ${sortKey} (${sortDirection})`);
    },
    onSearchChange: (query) => {
      console.log("Search query:", query);
    },
    onFetchStart: (state) => {
      console.log("Fetching data...");
    },
    onFetchSuccess: (payload) => {
      console.log("Data loaded:", payload);
    },
    onFetchError: (error) => {
      console.error("Fetch failed:", error);
    },
    onLoadingChange: (isLoading) => {
      console.log("Loading state:", isLoading);
    },
    onDataUpdated: (rawData) => {
      console.log("Data updated, total rows:", rawData.length);
    },
    onDestroy: () => {
      console.log("Table destroyed");
    },
  },
});

table.init();

// Programmatic API
table.setPage(2);
table.setSearch("Mochi");
table.setSort("age", "asc");
table.setPageSize(10);
table.clearSearch();
table.clearSort();
table.reset();

// Update data dynamically
table.setData(newData);
table.setColumns(newColumns);

// Change theme
table.setTheme("bootstrap");

// Destroy table
table.destroy();
```

---

## Column Options Reference

| Option | Type | Description |
|--------|------|-------------|
| `key` | string | Data property name (required) |
| `label` | string | Column header text |
| `type` | string | `number`, `currency`, `date`, `datetime`, `image` |
| `sortable` | boolean | Enable column sorting |
| `searchable` | boolean | Include in search filtering |
| `visible` | boolean | Column visibility |
| `editable` | boolean | Enable inline editing |
| `required` | boolean | Required field in create form |
| `render(value, row)` | function | Custom cell HTML/Node |
| `sortValue(value, row)` | function | Custom sort key extraction |
| `filter(value, row, query)` | function | Custom search filter |
| `format(value, row)` | function | Custom formatter (overrides type) |
| `currency` | string | Currency code (e.g., `USD`, `EUR`) |
| `locale` | string | Locale for Intl formatting |
| `formatOptions` | object | Intl formatter options |
| `inputType` | string | Create form input type |
| `options` | array | Select dropdown options |
| `defaultValue` | any | Default value for create form |
| `validate(value, ctx)` | function | Custom validation for create form |
| `parseInput(value, ctx)` | function | Transform input before submit |
| `imageWidth` | number | Image column width |
| `imageHeight` | number | Image column height |
| `imageRadius` | string | Image border radius |
| `imageClassName` | string | Image element class |
| `imageFit` | string | CSS object-fit value |
| `imageAlt` | string/function | Alt text or function |
| `createable` | boolean | Include in create form |
| `accessor` | string | Alternative data key |

---

## Public API Methods

| Method | Description |
|--------|-------------|
| `table.init()` | Initialize and render the table |
| `table.update({ skipFetch })` | Re-render table |
| `table.setData(data)` | Replace data array |
| `table.setColumns(columns)` | Replace column definitions |
| `table.setPage(n)` | Navigate to page |
| `table.setSearch(query)` | Set search query |
| `table.setSort(key, direction)` | Set sort column and direction |
| `table.setPageSize(n)` | Set rows per page |
| `table.clearSearch()` | Clear search input |
| `table.clearSort()` | Clear active sort |
| `table.reset()` | Reset to initial state |
| `table.getState()` | Get current state object |
| `table.setTheme(theme)` | Change theme preset |
| `table.setLanguage(lang)` | Change language object |
| `table.exportCSV(filename)` | Export data to CSV file |
| `table.highlightRow(rowId, duration)` | Highlight a row temporarily |
| `table.showToast(message, type, duration)` | Show toast notification |
| `table.getSelectedData()` | Get array of selected rows |
| `table.toggleRowSelection(rowId, isSelected)` | Toggle row selection |
| `table.selectAll(isSelected)` | Select/deselect all rows |
| `table.toggleRowDetail(rowId)` | Toggle row detail panel |
| `table.expandRowDetail(rowId)` | Expand row detail |
| `table.collapseRowDetail(rowId)` | Collapse row detail |
| `table.toggleColumnVisibility(key, visible)` | Toggle column visibility |
| `table.openCreateModal()` | Open create record modal |
| `table.setSyncStatus(status, options)` | Set sync status indicator |
| `table.loadState()` | Load persisted state |
| `table.saveState()` | Save current state |
| `table.destroy()` | Clean up and remove table |

---

## Lifecycle Hooks

| Hook | Arguments | When Called |
|------|-----------|-------------|
| `onInit` | `(state)` | After table initialization |
| `onUpdate` | `(processed)` | After every render cycle |
| `onPageChange` | `(page)` | When page changes |
| `onSortChange` | `({ sortKey, sortDirection })` | When sort changes |
| `onSearchChange` | `(query)` | When search query changes |
| `onFetchStart` | `(state)` | Before remote fetch |
| `onFetchSuccess` | `(payload)` | After successful fetch |
| `onFetchError` | `(error)` | After failed fetch |
| `onLoadingChange` | `(isLoading)` | When loading state changes |
| `onRowToggle` | `({ rowId, expanded })` | When row detail toggles |
| `onSelectionChange` | `(selectedData)` | When selection changes |
| `onBeforeRefresh` | `()` | Before auto-refresh fetch |
| `onCreateSuccess` | `(row)` | After creating a record |
| `onCreateError` | `(error)` | After create failure |
| `onUpdateSuccess` | `({ rowId, field, value, row })` | After inline edit success |
| `onUpdateError` | `(error)` | After inline edit failure |
| `onDataUpdated` | `(rawData)` | After data changes |
| `onDestroy` | `()` | When table is destroyed |

---

## Localization

Use bundled locale files for i18n support.

```js
import { DogTable } from "dog-table";
import { de } from "dog-table/locale/de";

const table = new DogTable("#app", {
  data: [...],
  columns: [...],
  language: de,
});

table.init();
```

**Available locales:** `en`, `de`, `es`, `fr`, `id`, `zh-CN`

**Custom language override:**

```js
language: {
  search: "Suche",
  searchPlaceholder: "Suchbegriff eingeben...",
  emptyState: "Keine Daten vorhanden.",
  noResults: "Keine Ergebnisse gefunden",
  loading: "Daten werden geladen...",
  error: "Etwas ist schiefgelaufen.",
  next: "Weiter",
  previous: "Zurück",
  showing: "Zeige {start}-{end} von {total}",
  page: "Seite {page} von {total}",
  details: "Details",
  showDetails: "Details anzeigen",
  hideDetails: "Details ausblenden",
  ungrouped: "Ohne Gruppe",
  createTrigger: "Neuer Eintrag",
  createTitle: "Neuen Eintrag erstellen",
  createDescription: "Fügen Sie eine neue Zeile hinzu.",
  createSubmit: "Speichern",
  createSaving: "Speichern...",
  createCancel: "Abbrechen",
  createSuccess: "Eintrag erfolgreich hinzugefügt.",
  createError: "Eintrag konnte nicht gespeichert werden.",
  createValidationError: "Bitte korrigieren Sie die markierten Felder.",
  updateSuccess: "Zeile erfolgreich aktualisiert.",
  updateError: "Zeile konnte nicht aktualisiert werden.",
  syncSaving: "Speichern",
  syncSaved: "Gespeichert",
  syncFailed: "Sync fehlgeschlagen",
}
```

---

## Themes

Switch between built-in theme presets.

```js
theme: "default"     // Default theme
theme: "bootstrap"   // Bootstrap classes
theme: "tailwind"    // Tailwind classes
```

**Custom class overrides:**

```js
theme: "default",
classNames: {
  table: "my-custom-table",
  header: "my-custom-header",
  body: "my-custom-body",
}
```

---

## Utility Functions

Access built-in utilities.

```js
import { debounce, escapeHtml } from "dog-table/utils";

// Debounce function
const debouncedSearch = debounce((query) => {
  console.log("Searching:", query);
}, 300);

// Escape HTML for XSS prevention
const safe = escapeHtml("<script>alert('xss')</script>");
// Returns: "&lt;script&gt;alert('xss')&lt;/script&gt;"
```
