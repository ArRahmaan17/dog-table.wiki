# Guides and Examples

## Remote Filtering

`DataFetcher.buildUrl()` serializes `state.filters` through `remote.filterParams` when provided. Returning an object maps keys directly into query parameters.

```js
remote: {
  url: "/api/users",
  filterParams(filters) {
    return {
      status: filters.status,
      role: filters.role,
    };
  },
}
```

## Optimistic Create and Edit

Set `optimisticUpdates: true` when remote create/edit should update the current snapshot before the network request completes. Failed requests revert the edited field or remove the optimistic created row.

```js
new DogTable("#app", {
  remote,
  create,
  optimisticUpdates: true,
});
```

## Aggregates

Local footer aggregates are computed from filtered rows. Remote aggregate values can come from `mapResponse`.

```js
footerAggregates: {
  amount: "sum",
  id: "count",
}
```
