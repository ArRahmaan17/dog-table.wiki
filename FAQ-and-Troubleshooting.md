# FAQ and Troubleshooting

## Why is my table not rendering?

- Make sure the container selector exists before constructing `DogTable`.
- Make sure you call `init()`.
- Make sure `columns` is not empty.

## Why are my remote rows not showing up?

- Confirm your `remote.url` is reachable.
- Check that your API shape matches `dataKey` and `totalKey`, or provide `mapResponse`.
- If you require authentication, make sure `headers` resolves to the expected values.

## Why does inline editing fail for remote data?

- Define `remote.update` when you want edits to sync to the server.
- Set a stable `rowKey` so update URLs like `:id` or `({ rowId }) => ...` resolve correctly.
- Use `onUpdateError` to surface API failures in your app.

## Why does create fail with authenticated APIs?

- Define `remote.create` or `create.remote`.
- Return the required auth or CSRF headers.
- If the API payload shape differs from the table row shape, use `mapResponse`.

## Why does the auto-refresh control not appear?

- `autoRefresh` must be set to a numeric interval.
- Auto-refresh is intended for remote tables, so `remote` must also be configured.

## Why are minified files not inside `src/` anymore?

The build now generates minified assets into `dist/`. Package consumers should import through package entry points such as `dog-table`, `dog-table/min`, `dog-table/css`, or `dog-table/css/min`.

## How do I hide a column by default?

Set `visible: false` on the column definition, then show it later with `toggleColumnVisibility(key, true)`.

## Why did a page change show the wrong local rows?

Dog Table memoizes display-row wrappers internally, but that cache is scoped to the current displayed row slice. If you see stale rows after changing pages, make sure you are running a build that includes the display-row cache fix and avoid mutating `state.rawData` directly. Use `setData()` when replacing local data.

## How do I replace the built-in labels?

Pass a `language` object when creating the table, or call `setLanguage()` later.

## How do I clean up a table instance?

Call `destroy()` when the component or page section is being removed.
