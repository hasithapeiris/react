# Important React Concepts

---

## 1. Component Types

- **Function Components** — the modern standard; plain JS functions that return JSX
- **Class Components** — the older style; still valid but rarely written today
- **Server Components (React 18+)** — components that render on the server, sending no JS to the client

---

## 2. JSX

Syntax extension that looks like HTML but compiles to JavaScript. It's not required but universally used.

```jsx
const element = <h1 className="title">Hello, world!</h1>;
```

---

## 3. Props

How data flows **down** from parent to child components. They are read-only.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

---

## 4. Component Lifecycle

Even in function components (via `useEffect`), React has distinct phases:

- **Mount** — component appears in the DOM
- **Update** — state or props change, triggers re-render
- **Unmount** — component is removed from the DOM

---

## 5. Conditional Rendering

Rendering different UI based on state or props, using `&&`, ternary operators, or `if` statements.

```jsx
{
  isLoggedIn ? <Dashboard /> : <Login />;
}
```

---

## 6. Lists & Keys

Rendering arrays of elements. React requires a unique `key` prop on each item to track changes efficiently.

```jsx
items.map((item) => <li key={item.id}>{item.name}</li>);
```

---

## 7. Event Handling

React uses synthetic events — a cross-browser wrapper around native DOM events.

```jsx
<button onClick={handleClick}>Click me</button>
```

---

## 8. Forms & Controlled Components

Inputs whose value is driven by React state — React is the "single source of truth."

```jsx
<input value={value} onChange={(e) => setValue(e.target.value)} />
```

---

## 9. Refs & the DOM

`useRef` lets you directly access a DOM node or persist a value across renders without causing re-renders.

```jsx
const inputRef = useRef(null);
inputRef.current.focus();
```

---

## 10. Error Boundaries

Class components that catch JavaScript errors in their child tree and display a fallback UI instead of crashing.

---

## 11. Code Splitting & Lazy Loading

Loading components only when needed to reduce initial bundle size.

```jsx
const LazyPage = React.lazy(() => import("./Page"));
```

---

## 12. Portals

Render a component's output into a different DOM node (e.g. modals, tooltips rendered outside the root div).

```jsx
ReactDOM.createPortal(<Modal />, document.body);
```

---

## 13. Reconciliation & the Virtual DOM

React maintains a **Virtual DOM** — a lightweight JS copy of the real DOM. On state change, it diffs the old and new virtual DOM (**reconciliation**) and applies only the minimal real DOM updates.

---

## 14. React Router

The standard library for client-side routing in React SPAs — mapping URLs to components.

---

## 15. Performance Optimization

- **`React.memo`** — skips re-rendering a component if its props haven't changed
- **`useMemo` / `useCallback`** — memoize values and functions
- **Virtualization** (e.g. `react-window`) — render only visible list items

---

## 16. Strict Mode

A development tool (`<React.StrictMode>`) that highlights potential problems by intentionally double-invoking renders and effects.

---

## Big Picture Map

```
JSX → Components → Props/State → Lifecycle (useEffect)
         ↓
   Context / State Mgmt
         ↓
   Routing (React Router)
         ↓
   Performance (memo, lazy, virtualization)
         ↓
   Server Components / SSR (Next.js)
```
