# Architecture Overview
- **Monorepo** structure with `frontend/` and `backend/` subprojects.
- **Frontend**: React, Gridish starter, component-based widgets, Vite.
- **Backend**: Java / Spring Boot (API layer).
- **Database**: Supabase.
- **Integrations**:
  - Canvas API (primary)
  - Google Calendar API
  - OpenAI API

# Widgets

This file documents how to create and wire a widget component into the project’s `App.jsx` and `WidgetGrid`.

---

## How to make widgets in this project

A **widget** is a React component that you render as the child of the `<Widget>` wrapper inside `App.jsx`’s `WidgetGrid`. `App.jsx` keeps the widgets state (an array of metadata objects) and maps those objects to `<Widget>` elements. The `<Widget>` wrapper supplies the tile container; your component supplies the content.

---

## Minimal steps (checklist)

* [ ] Create a new component file in `client/src/components/`, e.g. `YourWidget.jsx`.
* [ ] Export the component as `default`. Keep it self-contained — do not rely on unimplemented project functions.
* [ ] Import the component in `App.jsx`.
* [ ] Add a widget descriptor (object) to the `widgets` initial state array in `App.jsx`.
* [ ] Inside the `widgets.map(...)` render block in `App.jsx`, add a conditional render line so your component is rendered as the `<Widget>`’s child.
* [ ] Run the app and test.

---

## Wiring the widget into `App.jsx`

1. **Import your component** (top of `App.jsx`):

```js
import YourWidget from "./components/YourWidget.jsx";
```

2. **Add an entry to the `widgets` initial array** (inside the `useState([...])` initial value). Give it a unique `id`:

```js
// inside the useState([...]) initial array
{ id: "yourWidgetId", title: "Your Widget", col: 9, row: 0, w: 2, h: 2, color: "#0ea5a4" }
```

3. **Render your component inside the `<Widget>` wrapper** (inside the existing `widgets.map((w) => ( ... ))` block):

```jsx
{w.id === "yourWidgetId" && <YourWidget />}
```

This ensures when a widget entry with `id: "yourWidgetId"` is rendered, your component appears inside that tile.

> Keep the widget id consistent between the metadata object and the conditional render check.

---

## Widget metadata (fields used by `App.jsx`)

When you add a widget object to the `widgets` array, include these fields (as used in `App.jsx`):

* `id` (string) — unique identifier (also used as React key).
* `title` (string) — label/title (display depends on `Widget` implementation).
* `col`, `row` (integers) — grid coordinates (origin top-left).
* `w`, `h` (integers) — width and height in grid cells.
* `color` (string) — optional color value used by the tile.

`App.jsx` already wires an `onMove` handler to `<Widget>`; keep your widget id consistent with the conditional rendering check you add.

---

## Implementation notes & constraints

* **Hooks rule**: Only call hooks at top-level of React function components or in your own custom hooks. Do not call hooks conditionally.
* **Small components**: Keep components small and self-contained. Move reusable logic into files you create and import them explicitly.
* **No conditional hooks**: If you need state or effects, define them unconditionally at the top of the component.

---

## Troubleshooting

* **Widget not appearing**: Verify the metadata `id` matches the conditional `w.id === "..."` and that you imported the component with the correct path.
* **Position not updating after drag/move**: Confirm `handleMove` (in `App.jsx`) is being called and that it updates the `widgets` state immutably. The provided `App.jsx` uses a correct pattern already.
* **Invalid hook call warnings**: Ensure hooks are not called conditionally and are only used inside function components or custom hooks.

---

## Styling & accessibility

* Scope styles to the widget component. Inline styles are OK for small widgets; use a CSS module or component CSS file for more complex styling.
* Make interactive controls keyboard-accessible and provide `aria-*` attributes where appropriate.
* Prefer semantic HTML for accessibility.

---

## Testing checklist

* [ ] Confirm widget file imports without errors.
* [ ] Confirm the `widgets` array contains the metadata object with an exact matching `id`.
* [ ] Confirm the conditional render line appears inside the `<Widget>` wrapper.
* [ ] Drag/move the tile to ensure `handleMove` updates state and position persists in memory/state.
* [ ] Check console for hook or React warnings and fix any conditional hook usage.

---

## Notes

* Keep the widget id consistent and exact; mismatches are the most common cause of "invisible" widgets.
* If you need shared services (e.g., API clients), add them as new files and import them explicitly into your widget.

---

