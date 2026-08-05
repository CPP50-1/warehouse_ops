# Warehouse Ops

Repository: https://github.com/CPP50-1/warehouse_ops.git

Internal tooling for a mid-size distribution warehouse: stock levels, incoming/outgoing
shipments, supplier reliability, reorder alerts. `dashboard.html`, opened right now in a
browser, already shows the **entire finished shape** of the dashboard, 11 dashed
placeholder boxes, one per ticket. Nothing is hidden or left to imagine: find your
ticket on the repository's **Project board** (not in a local folder, see below), then
replace your box's placeholder content and nothing else.

## Where the tickets are

The tickets (11 main + optional bonus tickets) are **GitHub Issues on the Project board
linked to this repository**. Open the repo, go to the **Projects** tab, 
and find your ticket there: main tickets are pre-assigned to you, 
bonus tickets sit unassigned until someone self-assigns one.

## Project structure

```
warehouse-ops/
├── dashboard.html          ← the page. 11 slots, already laid out.
├── data/
│   └── inventory.json      ← The shared dataset. Every widget reads from this.
├── scss/
│   ├── main.scss           ← imports everything below, in order
│   ├── _variables.scss     ← theme tokens
│   ├── _base.scss          ← reset & typography - shared, don't edit
│   ├── _layout.scss        ← dashboard grid + placeholder styling - shared, don't edit
│   └── widgets/
│       └── _NN_widget_name.scss   ← ONE file per ticket. This is yours.
├── css/
│   └── main.css            ← compiled output, already committed and working
└── README.md
```

## How to build the compiled CSS

> To be able to use the following commands, you need to install nodejs first
> https://nodejs.org/fr/download

```bash
npm install sass
npx sass scss/main.scss css/main.css --style=expanded --no-source-map --watch
```

`css/main.css` is already committed and working, you don't need to run this until you
start editing `.scss` files.

Suggestions for automation
```bash
# no need to recompile css on every changes
cd warehouse-ops   # or wherever they cloned it
npm install sass
npx sass scss/main.scss css/main.css --style=expanded --no-source-map --watch

# no need to refresh your browser on every change
npm install -g browser-sync
browser-sync start --server --files "css/*.css, *.html"
```

## The rule

Every color, spacing value, and font used anywhere in `scss/widgets/*.scss` must come
from a variable in `_variables.scss`. Nothing else.

## The slot convention

Each ticket owns exactly:
- one `<div class="widget-slot ..." data-widget="...">` block in `dashboard.html`
  (content inside it only, don't touch the outer `div`'s classes or `data-widget`
  attribute, that's how your slot stays wired into the shared grid)
- one `scss/widgets/_NN_widget_name.scss` file, scoped with `[data-widget="..."]`

You should never need to edit `_variables.scss`, `_base.scss`, or `_layout.scss`, or
anyone else's widget file. If you think you do, flag it rather than just making the
edit.

## Workflow

1. Find your ticket on the repo's **Project board**, main tickets are pre-assigned to
   you; bonus tickets are picked up by self-assigning once your main ticket's PR is open.
2. Read `data/inventory.json` if you're missing data, flag it rather than filling it in yourself.
3. Build on a branch named after the ticket (e.g. `WH-201-low-stock-alert`), 
4. the ticket ID is what needs to stay traceable across the branch, the PR,
   and the commit history.
5. Open a PR. Every ticket's acceptance criteria doubles as your PR checklist. Add
   `Closes #<issue-number>` to the PR description so the card on the board moves
   automatically once it merges.
6. Short written justification (2-3 sentences) of one design decision, in your PR
   description.

## What's deliberately NOT here yet

No JavaScript, no `fetch`, no live data loading. Every widget is static markup rendered
from values you read out of `inventory.json` by hand, same as a server-rendered page.
You don't need to add `<script>` tags or client-side filtering logic yet, even for the
filterable catalog ticket (WH-210), the filter UI should exist and look right, but
doesn't need to actually filter anything for this context.
