# ⚡ React.js Cheat Sheet

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A quick reference for React: JSX, components, props, state, hooks, forms, data fetching, performance, routing, testing and ready-to-copy patterns.

**Jump to:**
[Setup](#setup) · [JSX](#jsx) · [Components & Props](#components) · [State](#state) · [Events](#events) · [Conditional Rendering](#conditional) · [Lists & Keys](#lists) · [Forms](#forms) · [Hooks Overview](#hooks) · [useEffect](#effect) · [useRef](#ref) · [Context](#context) · [useReducer](#reducer) · [Memoization](#memo) · [Custom Hooks](#custom) · [Data Fetching](#fetching) · [Suspense & Errors](#suspense) · [React 19](#react19) · [Routing](#routing) · [Styling](#styling) · [Performance](#performance) · [TypeScript](#typescript) · [Testing](#testing) · [Snippets](#snippets) · [Errors & Warnings](#warnings) · [Mistakes](#mistakes)

---

<a id="setup"></a>

## 🧱 Setup & Commands

| Task | Command |
|---|---|
| Create a Vite React app | `npm create vite@latest my-app -- --template react` |
| Create a Vite React and TypeScript app | `npm create vite@latest my-app -- --template react-ts` |
| Install dependencies | `npm install` |
| Start the dev server | `npm run dev` |
| Build for production | `npm run build` |
| Preview the production build | `npm run preview` |
| Add a package | `npm install package-name` |
| Add React Router | `npm install react-router-dom` |
| Add TanStack Query | `npm install @tanstack/react-query` |
| Add testing tools | `npm install -D vitest @testing-library/react @testing-library/user-event jsdom` |

| Entry file | Code |
|---|---|
| `src/main.jsx` | See below |

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

**Environment variables (Vite):** use `import.meta.env.VITE_API_URL`. Only variables starting with `VITE_` are exposed, and **everything exposed is public**. Never put secrets in them.

---

<a id="jsx"></a>

## 🧩 JSX

```jsx
const name = "Ada";

const element = (
  <section className="card">
    <h1>Hello, {name}!</h1>
    <img src="photo.jpg" alt="Profile of Ada" />
    <p>2 + 2 = {2 + 2}</p>
  </section>
);
```

| Rule | Example |
|---|---|
| One root element | Wrap siblings in `<div>` or a fragment `<>...</>` |
| Close every tag | `<img />`, `<input />`, `<br />` |
| `className` instead of `class` | `<div className="box">` |
| `htmlFor` instead of `for` | `<label htmlFor="email">` |
| `camelCase` attributes | `onClick`, `tabIndex`, `maxLength` |
| JavaScript inside braces | `{value}`, `{a + b}`, `{fn()}` |
| Style as an object | `style={{ color: "red", fontSize: 16 }}` |
| Capitalize components | `<Card />` is a component, `<div />` is an HTML tag |
| Comments in JSX | `{/* comment */}` |
| Boolean attribute | `<input disabled />` or `disabled={true}` |
| Spread props | `<Button {...props} />` |
| Fragment with a key | `<Fragment key={id}>...</Fragment>` |

```jsx
// Expressions work in braces, statements (if, for) do not
<p>{isOn ? "On" : "Off"}</p>

// Escaping: React escapes values by default, which prevents injected HTML
<p>{userInput}</p>
```

---

<a id="components"></a>

## 🧱 Components & Props

```jsx
// Function component: the name starts with a capital letter
function Welcome({ name, role = "guest", children }) {
  return (
    <section>
      <p>Welcome, {name} ({role})</p>
      {children}
    </section>
  );
}

export default function App() {
  return (
    <Welcome name="Ada" role="admin">
      <p>Nested content goes into children.</p>
    </Welcome>
  );
}
```

| Concept | Rule |
|---|---|
| Props are read-only | Never change them |
| Default values | Use default parameters: `role = "guest"` |
| Pass any value | Strings with quotes, everything else in braces: `count={5}`, `user={user}` |
| Pass a function | `onSave={handleSave}` (a function, not a call) |
| `children` | Content between the opening and closing tags |
| Rest and spread | `function Button({ label, ...rest })` then `<button {...rest}>` |
| Boolean shorthand | `<Modal open />` means `open={true}` |
| Export | `export default` for one main component, named exports for others |
| Pure components | Same props and state give the same output, with no side effects in render |

```jsx
// Passing data down, events up
function Parent() {
  const [count, setCount] = useState(0);
  return <Child count={count} onIncrement={() => setCount((c) => c + 1)} />;
}

function Child({ count, onIncrement }) {
  return <button onClick={onIncrement}>Count: {count}</button>;
}
```

---

<a id="state"></a>

## 📦 State

```jsx
import { useState } from "react";

const [count, setCount] = useState(0);              // [value, setter]
const [user, setUser] = useState({ name: "Ada" });
const [items, setItems] = useState([]);
const [data, setData] = useState(() => expensive()); // lazy initial value
```

| Rule | Detail |
|---|---|
| State is a snapshot | The value inside one render never changes |
| Never mutate | Create a new object or array instead |
| Updater function | `setCount((c) => c + 1)` when the new value uses the old one |
| Updates are batched | Several updates in one event cause one re-render |
| Same value, no re-render | Setting the same value (by reference) is skipped |
| Reset with `key` | A new `key` makes React create the component again with fresh state |
| Derive, do not copy | Calculate values from state during render instead of storing them |

### Updating objects and arrays

| Task | Code |
|---|---|
| Update an object | `setUser({ ...user, name: "Grace" })` |
| Update a nested object | `setUser({ ...user, address: { ...user.address, city: "Paris" } })` |
| Add to an array | `setItems([...items, newItem])` |
| Add to the start | `setItems([newItem, ...items])` |
| Remove from an array | `setItems(items.filter((item) => item.id !== id))` |
| Update one item | `setItems(items.map((item) => item.id === id ? { ...item, done: true } : item))` |
| Replace an item | `setItems(items.map((item) => item.id === id ? newItem : item))` |
| Sort a copy | `setItems([...items].sort((a, b) => a.n - b.n))` |
| Clear | `setItems([])` |

```jsx
// Derived value: calculated during render, not stored in state
const remaining = tasks.filter((task) => !task.done).length;
```

---

<a id="events"></a>

## 🖱️ Events

```jsx
function Form() {
  function handleSubmit(event) {
    event.preventDefault();       // stop the page from reloading
    console.log("Submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" onClick={(e) => e.stopPropagation()}>Send</button>
    </form>
  );
}
```

| Event | Handler prop |
|---|---|
| Click | `onClick` |
| Double click | `onDoubleClick` |
| Input change | `onChange` |
| Form submit | `onSubmit` |
| Key press | `onKeyDown`, `onKeyUp` |
| Focus and blur | `onFocus`, `onBlur` |
| Mouse | `onMouseEnter`, `onMouseLeave`, `onMouseMove` |
| Pointer and touch | `onPointerDown`, `onTouchStart` |
| Scroll | `onScroll` |

| Pattern | Code |
|---|---|
| Pass a function | `onClick={handleClick}` |
| Pass an argument | `onClick={() => handleClick(id)}` |
| Do **not** call it | `onClick={handleClick()}` runs during render: wrong |
| Event object | `event.target`, `event.currentTarget`, `event.key` |
| Stop default action | `event.preventDefault()` |
| Stop bubbling | `event.stopPropagation()` |
| Enter key | `if (event.key === "Enter") submit()` |

---

<a id="conditional"></a>

## 🔀 Conditional Rendering

```jsx
function Status({ isLoggedIn, items, error }) {
  if (error) return <p role="alert">{error}</p>;          // early return
  if (!isLoggedIn) return <p>Please log in.</p>;

  return (
    <div>
      {isLoggedIn ? <p>Welcome back</p> : <p>Welcome</p>}  {/* ternary */}
      {items.length > 0 && <List items={items} />}         {/* and operator */}
      {items.length === 0 && <p>No items.</p>}
    </div>
  );
}
```

| Pattern | Use |
|---|---|
| Early return | Handle loading, error and empty cases first |
| Ternary `a ? b : c` | Choose between two outputs |
| `condition && <X />` | Show something or nothing |
| Variable holding JSX | Build the output in steps for complex logic |
| `null` | Render nothing: `return null;` |

**Watch out:** `{count && <Badge />}` shows `0` when `count` is `0`. Write `{count > 0 && <Badge />}`.

---

<a id="lists"></a>

## 📋 Lists & Keys

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}

// Filter, then map
{users.filter((u) => u.active).map((u) => <User key={u.id} user={u} />)}
```

| Key rule | Detail |
|---|---|
| Unique among siblings | Not globally unique |
| Stable | Use an id from your data |
| Avoid the array index | Causes bugs when the list is reordered, filtered or edited |
| Never random | `Math.random()` as a key recreates every item each render |
| Key goes on the outermost element | On the element returned inside `map` |
| Keys are not props | A component cannot read `props.key` |

---

<a id="forms"></a>

## 📝 Forms

```jsx
function Signup() {
  const [form, setForm] = useState({ name: "", email: "", agree: false });

  function handleChange(event) {
    const { name, type, value, checked } = event.target;
    setForm((current) => ({
      ...current,
      [name]: type === "checkbox" ? checked : value,
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();
    console.log(form);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" value={form.name} onChange={handleChange} required />

      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" value={form.email} onChange={handleChange} />

      <label>
        <input name="agree" type="checkbox" checked={form.agree} onChange={handleChange} />
        I agree
      </label>

      <button type="submit">Sign up</button>
    </form>
  );
}
```

| Input | Controlled props |
|---|---|
| Text, email, number, textarea | `value` and `onChange` |
| Checkbox | `checked` and `onChange` |
| Radio | `checked={value === "a"}` and `onChange` |
| Select | `value` and `onChange` on `<select>` |
| File | Read `event.target.files[0]` (uncontrolled) |

| Approach | Use when |
|---|---|
| Controlled | Live validation, formatting, dependent fields |
| Uncontrolled with `FormData` | Simple forms where only the final values matter |
| Form actions (React 19) | Submit with `action` and show pending states |
| React Hook Form or similar | Large forms with complex validation |

```jsx
// Uncontrolled form: read everything on submit
function handleSubmit(event) {
  event.preventDefault();
  const data = Object.fromEntries(new FormData(event.currentTarget));
  console.log(data);
}
```

---

<a id="hooks"></a>

## 🪝 Hooks Overview

**Rules of Hooks:** call hooks only at the **top level** of a component or custom hook (never in loops, conditions or nested functions), and only from components or custom hooks.

| Hook | Purpose |
|---|---|
| `useState` | Remember a value between renders |
| `useReducer` | State with complex update logic |
| `useEffect` | Synchronize with something outside React |
| `useLayoutEffect` | Like `useEffect`, but runs before paint (measuring layout) |
| `useRef` | A mutable value that does not re-render, or a DOM element |
| `useContext` | Read a context value |
| `useMemo` | Cache an expensive calculation |
| `useCallback` | Cache a function so its identity stays the same |
| `useId` | Unique id for accessibility attributes |
| `useTransition` | Mark an update as non-urgent |
| `useDeferredValue` | Defer updating part of the UI |
| `useSyncExternalStore` | Subscribe to an external store |
| `useImperativeHandle` | Customize what a parent can reach through a ref |
| `use` (React 19) | Read a promise or a context during render |
| `useActionState` (React 19) | State for the result of a form action |
| `useFormStatus` (React 19) | Pending status of the parent form |
| `useOptimistic` (React 19) | Optimistic UI during an async action |

---

<a id="effect"></a>

## ⚙️ useEffect

```jsx
import { useEffect, useState } from "react";

function Clock() {
  const [time, setTime] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);   // setup
    return () => clearInterval(id);                            // cleanup
  }, []);                                                      // dependencies

  return <p>{time.toLocaleTimeString()}</p>;
}
```

| Dependency array | The effect runs |
|---|---|
| Omitted | After every render |
| `[]` | After the first render (twice in development Strict Mode) |
| `[a, b]` | After the first render and whenever `a` or `b` changes |

| Rule | Detail |
|---|---|
| Add a cleanup | For timers, listeners, subscriptions and requests |
| List every reactive value | Props, state and values derived from them |
| Use the lint rule | `eslint-plugin-react-hooks` finds missing dependencies |
| Not for calculations | Calculate during render instead |
| Not for events | Put event logic in the event handler |
| Not async directly | Write an `async` function inside, then call it |

```jsx
// Listener with cleanup
useEffect(() => {
  const onKey = (event) => { if (event.key === "Escape") close(); };
  window.addEventListener("keydown", onKey);
  return () => window.removeEventListener("keydown", onKey);
}, [close]);

// Update the page title
useEffect(() => {
  document.title = `${count} new messages`;
}, [count]);
```

**You might not need an effect:** derive data during render, reset state with a `key`, handle user actions in event handlers, and fetch data with a data library or framework.

---

<a id="ref"></a>

## 🎯 useRef

```jsx
import { useRef, useEffect } from "react";

function FocusInput() {
  const inputRef = useRef(null);

  useEffect(() => {
    inputRef.current.focus();      // access the DOM element after render
  }, []);

  return <input ref={inputRef} />;
}

// A value that persists without re-rendering
const timerId = useRef(null);
timerId.current = setTimeout(save, 1000);
```

| Use a ref for | Do not |
|---|---|
| Focus, scroll and measure DOM elements | Read or write `ref.current` during render |
| Timer ids, previous values | Store data that should update the UI (use state) |
| Keeping an object between renders | |

In React 19, function components receive `ref` as a normal prop. In older versions, use `forwardRef`.

---

<a id="context"></a>

## 🌐 Context

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === null) throw new Error("useTheme must be used inside ThemeProvider");
  return context;
}

function ThemeButton() {
  const { theme, setTheme } = useTheme();
  return <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>{theme}</button>;
}
```

| Tip | Detail |
|---|---|
| Good for | Theme, current user, language |
| Every consumer re-renders | When the context value changes |
| Split contexts | Keep unrelated data in separate contexts |
| Wrap in a custom hook | Gives a safe, short way to use it |
| React 19 | You can render `<ThemeContext value={...}>` directly without `.Provider` |

---

<a id="reducer"></a>

## 🔁 useReducer

```jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, { id: crypto.randomUUID(), text: action.text, done: false }];
    case "toggle":
      return state.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "delete":
      return state.filter((t) => t.id !== action.id);
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Todos() {
  const [todos, dispatch] = useReducer(reducer, []);
  return <button onClick={() => dispatch({ type: "add", text: "New task" })}>Add</button>;
}
```

| Choose | When |
|---|---|
| `useState` | Simple, independent values |
| `useReducer` | Many related values, or many ways to update the same state |

A reducer must be **pure**: no side effects, no mutation, and it returns the next state.

---

<a id="memo"></a>

## ⚡ Memoization

| Tool | What it does |
|---|---|
| `React.memo(Component)` | Skips re-rendering when the props did not change |
| `useMemo(() => value, [deps])` | Caches a calculated value |
| `useCallback(fn, [deps])` | Caches a function between renders |

```jsx
import { memo, useMemo, useCallback } from "react";

const Row = memo(function Row({ item, onSelect }) {
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

function List({ items, query }) {
  const filtered = useMemo(
    () => items.filter((item) => item.name.includes(query)),
    [items, query]
  );

  const handleSelect = useCallback((id) => console.log(id), []);

  return <ul>{filtered.map((item) => <Row key={item.id} item={item} onSelect={handleSelect} />)}</ul>;
}
```

**Measure first.** Memoization has a cost and is only worth it for expensive work or heavy memoized children. The React Compiler can add memoization automatically (check react.dev for the current setup).

---

<a id="custom"></a>

## 🧰 Custom Hooks

A custom hook is a function that starts with `use` and calls other hooks. It shares **logic**, not state.

```jsx
// useToggle
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((value) => !value), []);
  return [on, toggle];
}

// useLocalStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch { /* storage unavailable */ }
  }, [key, value]);

  return [value, setValue];
}

// useDebounce
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}

// useMediaQuery
function useMediaQuery(query) {
  const [matches, setMatches] = useState(() => window.matchMedia(query).matches);
  useEffect(() => {
    const media = window.matchMedia(query);
    const onChange = () => setMatches(media.matches);
    media.addEventListener("change", onChange);
    return () => media.removeEventListener("change", onChange);
  }, [query]);
  return matches;
}
```

---

<a id="fetching"></a>


## 🌍 Data Fetching

```jsx
function UserList() {
  const [users, setUsers] = useState([]);
  const [status, setStatus] = useState("loading");   // loading, success or error

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      try {
        const response = await fetch("/api/users", { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setUsers(await response.json());
        setStatus("success");
      } catch (error) {
        if (error.name !== "AbortError") setStatus("error");
      }
    }

    load();
    return () => controller.abort();     // cancel on unmount or re-run
  }, []);

  if (status === "loading") return <p>Loading...</p>;
  if (status === "error") return <p role="alert">Something went wrong.</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

| Approach | Notes |
|---|---|
| `useEffect` with `fetch` | Fine for learning: you handle errors, cancellation and races yourself |
| TanStack Query or SWR | Caching, retries, refetching and loading states built in |
| Framework loaders (Next.js, React Router) | Fetch on the server or before rendering |

```jsx
// TanStack Query
import { useQuery } from "@tanstack/react-query";

const { data, isPending, error } = useQuery({
  queryKey: ["users"],
  queryFn: async () => {
    const response = await fetch("/api/users");
    if (!response.ok) throw new Error("Request failed");
    return response.json();
  },
});
```

**Always handle three states:** loading, error and empty. And check `response.ok`: `fetch` does not reject on a 404 or 500.

---

<a id="suspense"></a>

## 🛡️ Suspense, Lazy & Error Boundaries

```jsx
import { Suspense, lazy } from "react";

const Settings = lazy(() => import("./Settings"));     // code splitting

<Suspense fallback={<p>Loading settings...</p>}>
  <Settings />
</Suspense>
```

| Tool | Purpose |
|---|---|
| `lazy` and `Suspense` | Load a component only when needed, with a fallback |
| Error boundary | Catches rendering errors below it and shows a fallback |
| `react-error-boundary` | A ready-made error boundary component |

```jsx
import { ErrorBoundary } from "react-error-boundary";

<ErrorBoundary fallback={<p>Something went wrong.</p>}>
  <Dashboard />
</ErrorBoundary>
```

Error boundaries catch errors during rendering, but **not** errors in event handlers, async code or effects: handle those with `try` and `catch`.

---

<a id="react19"></a>

## 🆕 React 19 Features

*Check [react.dev](https://react.dev/) for details of your version.*

```jsx
// Form actions: pass a function to the action prop
function AddForm() {
  async function addItem(formData) {
    const name = formData.get("name");
    await saveItem(name);
  }
  return (
    <form action={addItem}>
      <input name="name" />
      <button type="submit">Add</button>
    </form>
  );
}
```

```jsx
// useActionState: state plus a pending flag for an action
import { useActionState } from "react";

function Signup() {
  const [error, submitAction, isPending] = useActionState(async (previous, formData) => {
    const result = await signup(formData.get("email"));
    return result.ok ? null : result.message;
  }, null);

  return (
    <form action={submitAction}>
      <input name="email" type="email" />
      <button disabled={isPending}>{isPending ? "Saving..." : "Sign up"}</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

```jsx
// useFormStatus: read the pending state of the parent form (from react-dom)
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Sending..." : "Send"}</button>;
}
```

```jsx
// useOptimistic: show the expected result right away
import { useOptimistic } from "react";

const [optimisticLikes, addOptimisticLike] = useOptimistic(likes, (current, amount) => current + amount);
```

| Feature | What it gives you |
|---|---|
| Actions and `action` prop | Submit forms with functions and handle pending states |
| `useActionState`, `useFormStatus`, `useOptimistic` | Form state, pending state and instant UI updates |
| `use` | Read a promise or a context during render (works with Suspense) |
| `ref` as a prop | No more `forwardRef` for function components |
| Context as a provider | `<ThemeContext value={...}>` |
| Document metadata | `<title>` and `<meta>` can be rendered inside components |
| React Compiler | Automatic memoization (separate setup) |
| Server Components | Used through frameworks such as Next.js |

---

<a id="routing"></a>

## 🧭 Routing (React Router)

*Syntax shown for React Router. In version 7 you can import from `react-router`, and `react-router-dom` also works.*

```jsx
import { BrowserRouter, Routes, Route, Link, NavLink, Navigate, Outlet, useParams, useNavigate } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <NavLink to="/">Home</NavLink>
        <NavLink to="/about">About</NavLink>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<UserPage />} />
        <Route path="/old" element={<Navigate to="/about" replace />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

function UserPage() {
  const { id } = useParams();            // read a URL parameter
  const navigate = useNavigate();        // change the page from code
  return <button onClick={() => navigate("/")}>User {id}: go home</button>;
}
```

| Tool | Purpose |
|---|---|
| `Link` and `NavLink` | Navigate without a page reload (`NavLink` knows the active page) |
| `useParams` | Read `:id` from the URL |
| `useNavigate` | Navigate from code |
| `useSearchParams` | Read and write the query string |
| `useLocation` | The current location |
| `Outlet` | Where nested routes render |
| `Navigate` | Redirect |
| Route path `*` | Not found page |

---

<a id="styling"></a>

## 🎨 Styling

| Method | Example |
|---|---|
| Plain CSS | `import "./App.css";` then `<div className="card">` |
| CSS Modules | `import styles from "./Card.module.css";` then `<div className={styles.card}>` |
| Inline style | `<div style={{ color: "tomato", padding: 8 }}>` |
| Tailwind CSS | `<div className="p-4 rounded bg-blue-500">` |
| Combine classes | `` className={`btn ${active ? "active" : ""}`} `` |
| Class helper | `clsx("btn", { active })` (a small package) |
| CSS variables | Set on `:root` and use in any CSS file |

---

<a id="performance"></a>

## 🚀 Performance

| Technique | Use when |
|---|---|
| Stable `key` values | Always, for lists |
| Keep state local | Always: state placed too high re-renders more components |
| `React.memo` | A component often re-renders with the same props, and rendering is expensive |
| `useMemo` and `useCallback` | Expensive calculations, or stable props for memoized children |
| `lazy` and `Suspense` | Large routes and rarely used features |
| Virtualization | Very long lists (react-window or similar) |
| `useTransition` and `useDeferredValue` | Heavy updates that should not block typing or clicks |
| Debounce | Search inputs and resize handlers |
| Optimize images | Correct size, modern formats, lazy loading |
| Production build | Test performance with `npm run build` and `npm run preview` |
| React DevTools Profiler | Find what really re-renders and why |

---

<a id="typescript"></a>

## 🟦 React with TypeScript

```tsx
import { useState, type ReactNode, type ChangeEvent, type FormEvent } from "react";

// Props
type ButtonProps = {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  children?: ReactNode;
};

function Button({ label, onClick, variant = "primary" }: ButtonProps) {
  return <button className={variant} onClick={onClick}>{label}</button>;
}

// State
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<{ name: string } | null>(null);
const [items, setItems] = useState<string[]>([]);

// Events
function handleChange(event: ChangeEvent<HTMLInputElement>) {
  setValue(event.target.value);
}
function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();
}

// Refs
const inputRef = useRef<HTMLInputElement>(null);

// Context
const ThemeContext = createContext<{ theme: string } | null>(null);
```

| Type | For |
|---|---|
| `ReactNode` | Anything renderable (the usual type for `children`) |
| `ChangeEvent<HTMLInputElement>` | Input change events |
| `FormEvent<HTMLFormElement>` | Form submit events |
| `MouseEvent<HTMLButtonElement>` | Click events |
| `ComponentProps<"button">` | All props of a native element |
| `CSSProperties` | Inline style objects |

---

<a id="testing"></a>

## 🧪 Testing (Vitest + React Testing Library)

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Counter from "./Counter";

describe("Counter", () => {
  it("increments when the button is clicked", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(screen.getByRole("button", { name: /clicked 0 times/i }));

    expect(screen.getByRole("button", { name: /clicked 1 times/i })).toBeInTheDocument();
  });
});
```

| Query | Use |
|---|---|
| `getByRole` | Best choice: finds elements the way users and screen readers do |
| `getByLabelText` | Form fields by their label |
| `getByText` | Visible text |
| `queryBy...` | When the element should **not** exist (returns `null`) |
| `findBy...` | Elements that appear later (async) |

**Principle:** test what the user sees and does, not the component's internals.

---

<a id="snippets"></a>

## 🧪 Ready-to-Copy Snippets

### Toggle (show and hide)

```jsx
function Disclosure({ title, children }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <button aria-expanded={open} onClick={() => setOpen((o) => !o)}>{title}</button>
      {open && <div>{children}</div>}
    </section>
  );
}
```

### Search with a debounce

```jsx
function Search({ items }) {
  const [query, setQuery] = useState("");
  const debounced = useDebounce(query, 300);          // see Custom Hooks
  const results = items.filter((item) => item.toLowerCase().includes(debounced.toLowerCase()));

  return (
    <>
      <label htmlFor="q">Search</label>
      <input id="q" value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>{results.map((item) => <li key={item}>{item}</li>)}</ul>
    </>
  );
}
```

### Modal with the Escape key

```jsx
function Modal({ open, onClose, children }) {
  useEffect(() => {
    if (!open) return;
    const onKey = (e) => { if (e.key === "Escape") onClose(); };
    window.addEventListener("keydown", onKey);
    return () => window.removeEventListener("keydown", onKey);
  }, [open, onClose]);

  if (!open) return null;
  return (
    <div role="dialog" aria-modal="true">
      {children}
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

### Close on outside click

```jsx
function useClickOutside(ref, handler) {
  useEffect(() => {
    const listener = (event) => {
      if (ref.current && !ref.current.contains(event.target)) handler();
    };
    document.addEventListener("mousedown", listener);
    return () => document.removeEventListener("mousedown", listener);
  }, [ref, handler]);
}
```

### Loading, error and empty states

```jsx
function Results({ status, data }) {
  if (status === "loading") return <p>Loading...</p>;
  if (status === "error") return <p role="alert">Could not load data.</p>;
  if (data.length === 0) return <p>Nothing found.</p>;
  return <ul>{data.map((d) => <li key={d.id}>{d.name}</li>)}</ul>;
}
```

### Protected route

```jsx
import { Navigate, Outlet } from "react-router-dom";

function ProtectedRoute({ isAllowed }) {
  return isAllowed ? <Outlet /> : <Navigate to="/login" replace />;
}
```

### Dark mode with a data attribute

```jsx
function useTheme() {
  const [theme, setTheme] = useLocalStorage("theme", "light");   // see Custom Hooks
  useEffect(() => { document.documentElement.dataset.theme = theme; }, [theme]);
  return [theme, () => setTheme((t) => (t === "light" ? "dark" : "light"))];
}
```

### Controlled input with validation message

```jsx
function EmailField() {
  const [email, setEmail] = useState("");
  const invalid = email !== "" && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  return (
    <>
      <label htmlFor="email">Email</label>
      <input id="email" value={email} onChange={(e) => setEmail(e.target.value)} aria-invalid={invalid} />
      {invalid && <p role="alert">Enter a valid email.</p>}
    </>
  );
}
```

---

<a id="warnings"></a>

## 🐞 Common Errors & Warnings

| Message | Usual cause and fix |
|---|---|
| Each child in a list should have a unique key | Add a stable `key` to the element inside `map` |
| Too many re-renders | A state setter is called during render: put it in an event handler or effect |
| Maximum update depth exceeded | An effect updates state it depends on, with no stop condition: fix the dependencies and logic |
| Invalid hook call | Hook used outside a component, in a condition, or two copies of React are installed |
| Rendered more hooks than during the previous render | A hook is called conditionally: move it to the top level |
| Objects are not valid as a React child | You rendered an object: render a field of it, or map an array |
| Cannot update a component while rendering a different component | A parent's setter is called during render: move it to an effect or handler |
| X is not defined | Missing import, or the component name is not capitalized |
| Cannot read properties of undefined | Data has not loaded yet: check first, or use optional chaining |
| React Hook useEffect has a missing dependency | Add the dependency, or restructure the code |
| A component is changing an uncontrolled input to be controlled | Give `value` an initial value such as `""`, never `undefined` |
| You provided a `value` prop without an `onChange` handler | Add `onChange`, or use `defaultValue` for an uncontrolled input |
| Hydration failed | Server and client HTML differ: avoid `Date.now()` and `Math.random()` in render, and browser-only code during server render |
| Functions are not valid as a React child | You wrote `{fn}` instead of `{fn()}` or used a component without tags |

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Mutating state directly | Create a new object or array |
| Using the array index as a key | Use a stable id |
| `{count && <X />}` showing `0` | Write `{count > 0 && <X />}` |
| `onClick={handleClick()}` | Pass the function: `onClick={handleClick}` |
| Defining a component inside another component | Move it to the top level of the file |
| Using `useEffect` to derive data | Calculate it during render |
| Missing cleanup in an effect | Return a cleanup function |
| Stale state in a handler or timer | Use the updater form: `setCount((c) => c + 1)` |
| Reading state right after setting it | State is a snapshot: use the new value you computed |
| Copying props into state | Use the prop directly, or derive from it |
| Putting everything in global state | Keep state local, and lift up only when needed |
| Passing new objects or functions to memoized children | Stabilize them with `useMemo` or `useCallback` |
| Fetching in an effect without handling races | Use `AbortController`, or a data library |
| Ignoring loading and error states | Always render all three: loading, error and empty |
| Using `index.html` links instead of router links | Use `Link` to avoid full page reloads |
| `dangerouslySetInnerHTML` with user content | Avoid it, or sanitize the HTML |
| Clickable `div` instead of `button` | Use a real `button` for actions |
| Missing `label` on inputs | Connect with `htmlFor` and `id` |
| Secrets in `VITE_` variables | Anything in front-end code is public: keep secrets on the server |
| Over-optimizing with `memo` everywhere | Measure first with the Profiler |
| Starting new projects with Create React App | It is deprecated: use Vite or a framework |

---

## 💡 Quick Reminders

- Components are functions, and their names start with a capital letter
- Props flow **down**, events flow **up**
- State is a snapshot: never mutate it, always create a new value
- Derive values during render instead of storing duplicates
- Use stable `key` values in lists
- Effects are for syncing with the outside world: always clean up
- Call hooks only at the top level
- Handle loading, error and empty states
- Use semantic elements and label every input
- Measure before optimizing
- Never put secrets in front-end code