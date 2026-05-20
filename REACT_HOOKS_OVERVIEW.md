# React Hooks Overview

In React, hooks are **functions that let you "hook into" React's internal features** (like state and lifecycle) from inside **function components**.

Introduced in **React 16.8 (2019)**, they follow one rule: they must be called at the top level of a function component (not inside loops or conditions).

---

## Built-in React Hooks

### State

- **`useState`** — adds local state to a component
- **`useReducer`** — manages complex state logic (like a mini Redux)

### Side Effects

- **`useEffect`** — runs code after render (data fetching, subscriptions, DOM manipulation)
- **`useLayoutEffect`** — like `useEffect`, but fires synchronously after DOM updates

### Context

- **`useContext`** — reads a value from a React Context without wrapping in a Consumer

### Refs

- **`useRef`** — holds a mutable value that doesn't trigger re-renders (e.g. DOM references, timers)
- **`useImperativeHandle`** — customizes what a parent sees when using `ref` on a child component

### Performance / Memoization

- **`useMemo`** — caches the result of an expensive computation
- **`useCallback`** — caches a function reference to prevent unnecessary re-renders

### Transitions (React 18+)

- **`useTransition`** — marks state updates as non-urgent, keeping the UI responsive
- **`useDeferredValue`** — defers re-rendering a part of the UI during fast updates

### Other

- **`useId`** — generates a unique, stable ID (useful for accessibility attributes)
- **`useDebugValue`** — adds a label to custom hooks in React DevTools
- **`useSyncExternalStore`** — subscribes to external stores (used by state libraries)

---

## Custom Hooks

You can compose built-in hooks into your own reusable hooks, conventionally prefixed with `use`:

```jsx
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handler = () => setWidth(window.innerWidth);
    window.addEventListener("resize", handler);
    return () => window.removeEventListener("resize", handler);
  }, []);

  return width;
}
```

This is one of hooks' biggest strengths — **shareable, composable logic** without HOCs or render props.

---

## Quick Reference

| Hook                   | Category     | Purpose                             |
| ---------------------- | ------------ | ----------------------------------- |
| `useState`             | State        | Local component state               |
| `useReducer`           | State        | Complex state logic                 |
| `useEffect`            | Side Effects | Runs after render                   |
| `useLayoutEffect`      | Side Effects | Runs synchronously after DOM update |
| `useContext`           | Context      | Read context values                 |
| `useRef`               | Refs         | Mutable ref without re-render       |
| `useImperativeHandle`  | Refs         | Customize exposed ref               |
| `useMemo`              | Performance  | Cache computed value                |
| `useCallback`          | Performance  | Cache function reference            |
| `useTransition`        | Transitions  | Non-urgent state updates            |
| `useDeferredValue`     | Transitions  | Defer part of UI update             |
| `useId`                | Other        | Generate unique stable ID           |
| `useDebugValue`        | Other        | DevTools label for custom hooks     |
| `useSyncExternalStore` | Other        | Subscribe to external stores        |
