# State Management in React

State management is how React applications store, share, and update data that affects what's rendered on screen.

---

## 1. Local Component State

The simplest form — state lives inside a single component using `useState` or `useReducer`.

```jsx
const [count, setCount] = useState(0);
```

**Best for:** form inputs, toggles, UI state that doesn't need to be shared.

---

## 2. Lifting State Up

When sibling components need to share state, you move it to their closest common ancestor and pass it down via props.

**Best for:** small component trees with a few related components.

---

## 3. Context API

React's built-in solution for avoiding "prop drilling" — passing props through many layers of components.

```jsx
const ThemeContext = createContext();

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <DeepChild />
    </ThemeContext.Provider>
  );
}
```

**Best for:** global, low-frequency data like themes, locale, or auth state. Not ideal for high-frequency updates (performance cost).

---

## 4. External State Libraries

For complex apps, dedicated libraries offer more power and better performance:

| Library            | Style                               | Best For                        |
| ------------------ | ----------------------------------- | ------------------------------- |
| **Redux Toolkit**  | Centralized store, actions/reducers | Large apps, complex state logic |
| **Zustand**        | Minimal, hook-based                 | Medium apps, simple API         |
| **Jotai / Recoil** | Atomic state                        | Fine-grained reactivity         |
| **MobX**           | Observable/reactive                 | OOP-style state                 |
| **TanStack Query** | Server state                        | Async data, caching, syncing    |

---

## 5. Server State vs. Client State

A key distinction modern React draws:

- **Client state** — UI state, user preferences, local interactions → `useState`, Zustand, Redux
- **Server state** — data fetched from an API → **TanStack Query**, SWR, or RTK Query (handles caching, loading, refetching automatically)

---

## 6. URL State

Some state belongs in the URL — filters, pagination, search queries. Libraries like `react-router` or `nuqs` help manage this.

---

## Choosing the Right Tool

```
Local UI state          → useState / useReducer
Shared between siblings → Lift state up
App-wide, low-frequency → Context API
App-wide, complex logic → Redux Toolkit / Zustand
Remote/async data       → TanStack Query / SWR
```

The modern consensus is to **keep server state out of your client state manager** (use TanStack Query for that) and use something lightweight like **Zustand** for client-side global state, reserving Redux for truly large, complex applications.
