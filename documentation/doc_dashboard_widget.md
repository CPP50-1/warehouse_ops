# Warehouse Ops - Developer Documentation

## 1. What this project is

An internal ops dashboard for a warehouse: stock levels, incoming/outgoing shipments,
supplier reliability, reorder alerts. Right now it's a **static site**, HTML/CSS only,
no JavaScript, no server, no live data loading. Every widget is hand-written markup,
rendered from values you read out of a JSON fixture. Don't reach for `<script>` tags yet, 
even if it'd be more "correct", it's not the point of this exercise.

---

## 2. Repository layout

```
warehouse-ops/
├── dashboard.html          the page - one slot per widget ticket
├── data/
│   └── inventory.json      the one shared dataset (see §3)
├── scss/
│   ├── main.scss           import order: variables → base → layout → widgets
│   ├── _variables.scss     every color/spacing/breakpoint token - the non-negotiable file
│   ├── _base.scss          reset & typography - shared, don't edit
│   ├── _layout.scss        dashboard grid + placeholder slot styling - shared, don't edit
│   └── widgets/
│       └── _NN_widget_name.scss   your file, one per ticket
├── css/main.css            compiled output
└── README.md
```

If you're not sure whether a file is "yours" to edit: `scss/widgets/_your_file.scss`
and the markup inside your own `<div data-widget="...">` block are yours. Everything
else is shared, changing shared files affects every other ticket, so that's a
conversation, not a silent edit.

---

## 3. The data model

Everything lives in `data/inventory.json`. It's relational, normalized into separate
tables, the way a real database would be, rather than one big pre-joined blob. You
will need to connect rows across tables yourself by matching IDs, the same way you
would writing a `JOIN` by hand.

### `as_of_date`
A single fixed date string at the top of the file. Treat it as "today" for any
calculation involving dates (how old something is, whether something is overdue).
Don't use the real current date, the fixture is designed to give reproducible
answers against this fixed point, and everyone's numbers should match.

### `locations`
One row per physical location in the warehouse.

| Field | Type | Notes |
|---|---|---|
| `id` | string | primary key, referenced by `stock_levels.location_id`, `stock_moves.*_location_id` |
| `code` | string | short code (e.g. `A1`, `REC`) |
| `name` | string | human-readable name |
| `zone` | string | groups locations (`Receiving`, `Shipping`, `A`, `B`, `C`) |
| `capacity_units` | number | how much this location can physically hold |

### `suppliers`
| Field | Type | Notes |
|---|---|---|
| `id` | string | primary key, referenced by `products.supplier_id`, `purchase_orders.supplier_id` |
| `name` | string | |
| `avg_lead_time_days` | number | historical average, not necessarily what any single order actually took |

### `products`
| Field | Type | Notes |
|---|---|---|
| `id` | string | primary key, referenced by `stock_levels.product_id`, `stock_moves.product_id`, `purchase_orders.product_id` |
| `sku` | string | human-facing identifier |
| `name` | string | |
| `category` | string | one of a small fixed set |
| `unit` | string | unit of measure (unit, roll, box, pair...) |
| `unit_price` | number | |
| `reorder_threshold` | number | the quantity below which this product is considered low |
| `supplier_id` | string | foreign key → `suppliers` |
| `last_movement_date` | string (date) | most recent date any stock of this product moved, anywhere |

### `stock_levels`
The **current on-hand quantity of one product at one location**. A product typically
appears in more than one row if it's stored in more than one location, if you need a
product's *total* quantity, that means combining multiple rows, not reading one field.

| Field | Type | Notes |
|---|---|---|
| `product_id` | string | foreign key → `products` |
| `location_id` | string | foreign key → `locations` |
| `quantity` | number | |

### `stock_moves`
A log of individual stock movements, receipts (coming in), deliveries (going out),
transfers (between locations), each with a status.

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `date` | string (date) | |
| `type` | string | `receipt` \| `delivery` \| `transfer` |
| `product_id` | string | foreign key → `products` |
| `from_location_id` | string or `null` | null for a pure receipt (nothing to move *from*) |
| `to_location_id` | string or `null` | null for a pure delivery (nothing to move *to*) |
| `quantity` | number | |
| `status` | string | `completed` \| `pending` \| `expected` |

A `transfer` has both a `from` and a `to`. A `receipt` only has a `to`. A `delivery`
only has a `from`. Don't assume every row has both ends populated.

### `purchase_orders`
| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `supplier_id` | string | foreign key → `suppliers` |
| `product_id` | string | foreign key → `products` |
| `order_date` | string (date) | |
| `expected_date` | string (date) | when the supplier said it would arrive |
| `received_date` | string (date) or `null` | when it actually arrived, if it has |
| `quantity` | number | |
| `status` | string | `received` \| `pending` \| `late` |

**Worth knowing before you trust it blindly:** `status` is a label someone set at some
point, it isn't automatically kept in sync with the dates next to it. Comparing
`expected_date` and `received_date` yourself will sometimes tell you something the
`status` field alone doesn't. This is true of most real-world data: a status column is
a claim, not a guarantee. Decide for yourself whether that distinction matters for
what you're building.

---

## 4. General data patterns you'll likely need

These are generic techniques, not tied to any one ticket. Which of them apply to your
widget is in your ticket, not here.

- **Aggregating across rows:** several widgets need a total across multiple rows that
  share a key (e.g. "everything at this location," "everything for this product").
  That's a group-and-combine operation, same idea as `GROUP BY` + `SUM` in SQL,
  just done by hand since there's no query engine here yet.
- **Following a foreign key:** a row in one table often only makes sense once you've
  looked up the row it references in another table (a `product_id` isn't useful to a
  human until you've looked up that product's name). Expect to hop between tables.
- **Filtering by a threshold:** comparing a computed value against a fixed limit
  (`products.reorder_threshold` is the obvious one, but not the only limit in this
  data) is a common shape, decide what "below," "above," and "equal to" should each
  mean for your case, since off-by-one behavior here is a real design decision, not
  a triviality.
- **Date arithmetic without a library:** you have plain date strings and one fixed
  "today" (`as_of_date`). Comparing two dates, or computing a difference in days, is
  string/date parsing you'll do by hand, there's no `dayjs` here yet.
- **Sorting and tie-breaking:** once you rank or order rows, you may hit a genuine
  tie. Decide on a tie-break rule deliberately (alphabetical, by ID, whatever) rather
  than leaving the order to be "whatever the JSON happened to list first", that's an
  implicit, undocumented decision, which is worse than an explicit one.

---

## 5. Styling architecture

### The token file
`_variables.scss` is the only file allowed to contain a raw color value, a raw
px/rem spacing value, or a font stack. Every other file, including yours, reads
from it. This isn't a style preference, it's the mechanism the whole theming system
is built on: change a value in `_variables.scss`, recompile, and everything using
that token updates together. If you hardcode a color in your widget file instead of
using a variable, that value is invisible to this mechanism.

Relevant categories already defined there:
- Color tokens: surface/background/border/text, plus semantic **status** colors
  (`$color-status-ok`, `-warning`, `-critical`, `-idle`) - these carry meaning, not
  just decoration; use the one that matches the actual severity you're representing,
  not whichever looks nicest.
- Spacing scale (`$space-1` through `$space-8`) - use these instead of arbitrary
  pixel values.
- Two breakpoint mixins: `@include bp-tablet { }` and `@include bp-mobile { }`.
  Every widget needs to behave sensibly at both - that's a fixed requirement, not
  optional polish.
- A `status-pill($color)` mixin, if you need a small colored badge/label - check
  before building your own from scratch.

### The slot system
Your widget lives inside a `<div class="widget-slot ..." data-widget="your-slot-name">`
in `dashboard.html`. The `data-widget` attribute is how your SCSS selector targets
your own markup (`[data-widget="your-slot-name"] { ... }`), leave that attribute
alone, it's your hook into the shared grid.

`_layout.scss` defines the grid itself and the placeholder appearance, you shouldn't
need to touch it. If your widget's assigned span genuinely doesn't fit its content,
that's worth raising rather than quietly resizing a shared file.

---

## 6. Layout: choosing between Flexbox and Grid

Not a widget-specific answer, a decision framework, same one from the Day 1/Day 2
theory sessions:
- Rows *and* columns at once (a page skeleton, a card grid that needs to reflow) →
  **Grid**.
- One row or one column of items (a filter bar, a stack of list rows, a header with
  things on either side) → **Flexbox**.

Every ticket's checklist asks for one deliberate layout decision you can defend. "I
used flex because ___" or "I used grid because ___" is the bar, not which one you
picked, but whether you can say why.

---

## 7. Responsive & state requirements

Two things every widget needs, regardless of subject:
- **Both breakpoints** (`bp-tablet`, `bp-mobile`) behave sensibly, not just "doesn't
  visually break," but still readable and usable.
- **An empty state and a many-rows state**, both handled on purpose. Some widgets'
  real data produces a very short result (sometimes one row, sometimes zero), that's
  not a bug in the data, it's a realistic small-business dataset. Design for it rather
  than assuming your widget will always have a comfortably full table to show.

---

## 8. Git & workflow

- Branch name = the ticket ID (e.g. `WH-201-low-stock-alert`), not your own name,
  the ticket ID is what needs to stay traceable across the branch, the PR, and the
  commit history.
- Tickets live on the repo's Project board, not as files in this codebase.
- Open a PR with `Closes #<issue-number>` in the description so the board updates
  itself once it merges.
- Your PR description should include the 2–3 sentence design justification your
  ticket asks for, that's what gets reviewed, same as a real code review.
- Bonus tickets: self-assign before starting. That assignment is the claim.

---

## 9. Building locally

```bash
npm install sass
npx sass scss/main.scss css/main.css --style=expanded --no-source-map --watch
```

`css/main.css` is already committed and working, you don't need to run this until
you start editing `.scss` files. `--watch` recompiles on every save; you still need
to refresh the browser tab yourself to see the change.

---

## 10. Where to look things up vs. what to ask about

**Look up yourself** (this is normal developer work, not a gap in the documentation):
Flexbox/Grid property behavior, Sass syntax, specific CSS selector questions, how a
particular DevTools panel works. MDN is the default reference.

**Worth raising instead of guessing:** anything where the data doesn't seem to contain
what your ticket describes, anything that would require editing a shared file, or any
genuine ambiguity in what your ticket is asking for. Guessing quietly and shipping the
wrong thing costs more time than a two-line question would have.