# Getting Started

```bash
npm install dog-table
```

```js
import { DogTable } from "dog-table";
import "dog-table/css";

const table = new DogTable("#app", {
  data: [
    { id: 1, name: "Mochi", status: "active", amount: 120 },
    { id: 2, name: "Pepper", status: "review", amount: 220 },
  ],
  columns: [
    { key: "id", label: "ID" },
    { key: "name", label: "Name", editable: true },
    {
      key: "status",
      label: "Status",
      filterType: "select",
      filterOptions: ["active", "review"],
    },
    { key: "amount", label: "Amount", type: "money" },
  ],
  filterRow: true,
  theme: "dark",
  footerAggregates: { amount: "sum" },
});

table.init();
```

The constructor accepts a CSS selector or element. `init()` renders the structure, binds DOM events, initializes runtime plugins, and runs the first update. If `theme` is omitted, Dog Table can read `light` or `dark` from `localStorage` or `sessionStorage`.
