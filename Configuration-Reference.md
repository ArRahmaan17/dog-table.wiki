# Configuration Reference

## Table Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `data` | `Array<object>` | `[]` | Raw row data for local tables. |
| `columns` | `Array<object>` | `[]` | Column definitions used for rendering and behavior. |
| `pagination` | `boolean` | `true` | Enables page slicing and the pagination controls. Set `false` to show all loaded rows. When disabled, `paginationGuard` is ignored and DogTable prints a `console.warn`. |
| `pageSize` | `number` | `5` | Number of rows per page. |
| `searchable` | `boolean` | `true` | Shows or hides the built-in search input. |
| `searchDebounce` | `number` | `250` | Delay before search updates are applied. |
| `fetchDebounce` | `number` | `0` | Optional delay before remote fetches run. `0` keeps immediate fetch behavior. |
| `autoRefresh` | `number \| null` | `null` | Base polling interval for remote tables. |
| `language` | `object` | built-in labels | Override UI text. |
| `initialSort` | `object \| null` | `null` | Default sorting such as `{ key, direction }`. |
| `theme` | `string \| object` | `"default"` | Theme preset name or custom theme map. |
| `classNames` | `object` | `{}` | Additional class mappings merged into the theme. |
| `remote` | `object \| null` | `null` | Enables remote loading via `fetch()`. |
| `create` | `boolean \| object \| null` | `null` | Enables the built-in create workflow. |
| `groupBy` | `string \| function \| null` | `null` | Groups rows before rendering. |
| `groupLabel` | `function \| null` | `null` | Builds the text for each group header row. |
| `rowKey` | `string \| function \| null` | `null` | Stable identifier for row detail and updates. |
| `rowDetail` | `object \| null` | `null` | Enables expandable row detail content. |
| `persistence` | `string \| null` | `null` | Sync state with `"url"`, `"local"`, or `"session"`. |
| `persistenceKey` | `string \| null` | `null` | Unique key for storage or URL-based persistence. |
| `selectable` | `boolean` | `false` | Enables row selection UI. |
| `virtualScroll` | `boolean \| object` | `false` | Enables opt-in virtual body rendering. Pass `{ rowHeight, bufferSize, maxHeight }` to tune the viewport. |
| `dataWorker` | `boolean \| object` | `false` | Enables opt-in worker-backed local filtering/sorting for eligible large datasets. Pass `{ threshold }` to tune when the worker is used. |
| `lazyColumns` | `boolean` | `false` | Adds browser-native lazy painting hints to header/body cells for wide tables. |
| `hooks` | `object` | `{}` | Lifecycle and event callbacks. |

## Column Definition

Each column object may contain:

- `key`: property name to read from each row
- `accessor`: backward-compatible alias for `key`
- `label`: column header text
- `type`: formatter type such as `"money"`, `"datetime"`, or `"number"`
- `format`: options object forwarded to `Intl`
- `currency`: currency code used for money formatting
- `locale`: locale override for this column
- `editable`: set `true` to allow inline editing
- `createable`: set `false` to hide the field from the create form
- `required`: set `true` to require a create-form value
- `inputType`: custom create input type such as `"email"` or `"checkbox"`
- `options`: options for select-style create inputs
- `validate(value, context)`: custom create validation callback
- `parseInput(value, context)`: transforms create-form input before submit
- `sortable`: set `false` to disable sorting on the column
- `searchable`: set `false` to exclude the column from search
- `sortValue(value, row)`: maps values before sorting
- `filter({ value, row, query })`: custom search matcher
- `render(value, row)`: custom cell renderer
- `visible`: set `false` to hide the column initially

## Remote Config

The `remote` object supports:

- `url`: endpoint URL
- `method`: HTTP method, default `GET`
- `headers`: object or async function returning headers
- `credentials`: optional `fetch()` credentials mode
- `requireHeaders`: require custom headers before a request is sent
- `queryParams`: rename query keys for page, size, sort, order, and search
- `buildQuery(params, state)`: customize final query string values
- `dataKey`: payload property containing rows when not using `mapResponse`
- `totalKey`: payload property containing total row count when not using `mapResponse`
- `mapResponse(payload, state)`: maps an API payload to `{ rows, totalItems }`
- `create`: mutation config for the built-in create flow
- `update`: mutation config for authenticated inline editing

### Remote Mutation Config

Both `remote.create` and `remote.update` support:

- `url`: string or function returning the endpoint
- `method`: default `POST` for create and `PUT` for update
- `headers`: required auth/custom headers object or async function
- `credentials`: optional credentials mode
- `requireHeaders`: defaults to `true` for non-GET requests
- `buildBody(data, context)`: customize the request body
- `mapResponse(payload, context)`: map the response back to a row object

## Row Detail Config

- `render(row, helpers)`: required function returning detail content
- `toggleLabel(row, expanded)`: optional detail-button label builder

`helpers` includes `expand()`, `collapse()`, and `toggle()`.

## Create Config

- `triggerLabel`: toolbar button label
- `title`: modal title
- `description`: modal description
- `submitLabel`: submit button label
- `initialValues`: default form values
- `remote`: optional per-create override using the remote create config shape
- `refetchAfterSubmit`: refetches remote data after create, default `true`
- `onSubmit(record, context)`: full custom create handler

## Hooks

- `onInit(state)`
- `onLoadingChange(isLoading)`
- `onFetchStart(state)`
- `onFetchSuccess(payload)`
- `onFetchError(error)`
- `onBeforeRefresh()`
- `onDataUpdated(rawData)`
- `onRowToggle({ rowId, expanded })`
- `onPageChange(page)`
- `onSortChange({ sortKey, sortDirection })`
- `onSearchChange(query)`
- `onCellSave(id, field, value)`
- `onCreateSuccess(row)`
- `onCreateError(error)`
- `onUpdateSuccess(payload)`
- `onUpdateError(error)`
- `onSelectionChange(selectedData)`
- `onUpdate(payload)`
- `onDestroy()`

## Language Keys

The built-in `language` object supports keys such as:

- `search`
- `searchPlaceholder`
- `emptyState`
- `noResults`
- `loading`
- `error`
- `next`
- `previous`
- `showing`
- `page`
- `details`
- `showDetails`
- `hideDetails`
- `ungrouped`
- `createTrigger`
- `createTitle`
- `createDescription`
- `createSubmit`
- `createSaving`
- `createCancel`
- `createSuccess`
- `createError`
- `createValidationError`
- `updateSuccess`
- `updateError`
- `syncSaving`
- `syncSaved`
- `syncFailed`
