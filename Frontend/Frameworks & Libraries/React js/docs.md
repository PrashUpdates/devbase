# ⚛️ React.js Documentation

<p align="center">
  <a href="https://github.com/PrashUpdates/techstack-handbook/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A complete guide to React: what it is, how it works, components, state, hooks, best practices and a ready-to-use starter project.

## 📑 Contents

| # | Section | What's inside |
|---|---|---|
| 1 | [Executive Summary & Use Cases](#summary) | What React is and when to use it |
| 2 | [Core Concepts & Architecture](#concepts) | JSX, components, props, state, hooks, rendering, data fetching, performance |
| 3 | [Standard Checklist & Best Practices](#checklist) | Features, setup steps, performance, accessibility and security tips |
| 4 | [Quick Start & Boilerplate Code](#quickstart) | A small, commented starter project with Vite |
| 5 | [Official Documentation & Resources](#resources) | Verified docs, tutorials and practice platforms |

---

<a id="summary"></a>

## 1. Executive Summary & Use Cases

**React** is a free, open-source JavaScript library for building user interfaces. It was created at Meta (Facebook) and is now one of the most widely used front-end tools. React lets you build a UI from small, reusable pieces called **components**, and it updates the page efficiently when your data changes.

React is **declarative**: you describe what the UI should look like for the current data, and React figures out how to update the page. You stop writing step-by-step DOM instructions.

**Primary purpose:** build interactive, data-driven interfaces that stay organized as they grow.

| Idea | Meaning |
|---|---|
| **Component-based** | The UI is split into small, reusable, self-contained pieces |
| **Declarative** | You describe the result, React handles the DOM updates |
| **Unidirectional data flow** | Data flows down from parent to child through props |
| **UI is a function of state** | The same state always produces the same screen |

### Library, framework and where it runs

| | React | A full framework (Next.js, Angular) |
|---|---|---|
| **Scope** | The view layer: components and state | Routing, data loading, building, deployment and more |
| **Routing and data fetching** | You choose tools | Included |
| **Flexibility** | High | Opinionated |

| Environment | Used for |
|---|---|
| **Browser (React DOM)** | Web apps and websites |
| **Server** | Rendering pages on the server (through frameworks such as Next.js) |
| **React Native** | Mobile apps for iOS and Android |

### When to use it

| Use it when | Example |
|---|---|
| The UI changes often with user actions or data | Dashboards, social feeds, chat apps |
| You need reusable UI pieces | Design systems, shared buttons, cards and forms |
| You are building a single-page application | Admin panels, web tools, internal apps |
| You want a large ecosystem and job market | Many libraries, tutorials and community answers |
| You plan to grow into mobile or server rendering | React Native, Next.js |

### When something simpler may be better

| Situation | Consider |
|---|---|
| A mostly static page with a little interactivity | Plain HTML, CSS and JavaScript |
| A content website where SEO and speed matter most | A framework with server rendering, or a static site generator |
| A very small widget | Vanilla JavaScript |

> **Note on versions:** this page targets modern React (version 19). Most concepts apply to version 18 as well. Check [react.dev](https://react.dev/) for the latest changes.

---

<a id="concepts"></a>

## 2. Core Concepts & Architecture

### How React works

1. You write **components** that return JSX
2. JSX is compiled to plain JavaScript that creates **React elements** (lightweight descriptions of the UI)
3. React **renders**: it calls your components to find out what the UI should look like
4. React compares the new result with the previous one (**reconciliation**)
5. React **commits** only the needed changes to the real DOM

```
state or props change  →  render (call components)  →  compare with previous result  →  commit minimal DOM updates
```

| Phase | What happens |
|---|---|
| **Trigger** | The first render, or a state update |
| **Render** | React calls your components (this must be pure) |
| **Commit** | React updates the DOM, then runs effects |

**Virtual DOM:** React keeps a lightweight description of the UI in memory and compares versions to decide what to change. This is how it avoids rebuilding the whole page.

### Thinking in React

1. Break the UI into a **component hierarchy**
2. Build a **static version** first, with props and no state
3. Find the **minimal state** (data that changes over time)
4. Decide **where the state lives** (the closest common parent of the components that need it)
5. Add **inverse data flow**: children call functions passed down from the parent

### Project setup options

| Option | Best for |
|---|---|
| **Vite** (`npm create vite@latest`) | A fast, simple client-side React app |
| **Next.js** | Full-stack apps with routing, server rendering and SEO |
| **React Router (framework mode)** | Full-stack apps built around React Router |
| **Expo** | Mobile apps with React Native |

Create React App is deprecated, so avoid it for new projects.

### JSX

JSX is a syntax that looks like HTML inside JavaScript. It is not HTML: it compiles to JavaScript function calls.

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

| JSX rule | Detail |
|---|---|
| One root element | Wrap siblings in a parent or a fragment `<>...</>` |
| Close every tag | `<img />`, `<input />`, `<br />` |
| `className`, not `class` | Also `htmlFor` instead of `for` |
| `camelCase` attributes | `onClick`, `tabIndex`, `strokeWidth` |
| `{ }` for JavaScript | Expressions only: variables, calls, ternaries (not `if` statements) |
| Style as an object | `style={{ color: "red", fontSize: 16 }}` |
| Capitalize components | `<Card />` is a component, `<div />` is an HTML tag |

### Components

A component is a JavaScript function that returns JSX. The name must start with a **capital letter**.

```jsx
function Welcome({ name, role = "guest" }) {
  return (
    <p>
      Welcome, {name} ({role})
    </p>
  );
}

export default function App() {
  return (
    <>
      <Welcome name="Ada" role="admin" />
      <Welcome name="Grace" />
    </>
  );
}
```

| Rule | Why |
|---|---|
| Define components at the top level of a file | Defining one inside another resets its state on every render |
| Keep components **pure** | The same props and state should always give the same output |
| One component, one job | Small components are easier to test and reuse |
| Do not change props | Props are read-only |

**Composition:** build large UIs by nesting components, and pass content with the special `children` prop.

```jsx
function Card({ title, children }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      {children}
    </section>
  );
}

<Card title="Profile">
  <p>Any content goes here.</p>
</Card>
```

### Props and state

| | Props | State |
|---|---|---|
| **Who owns it** | The parent passes it in | The component itself |
| **Can the component change it** | No (read-only) | Yes, through the setter function |
| **Purpose** | Configure a component | Remember data that changes over time |
| **Changing it** | Triggers a re-render of the child | Triggers a re-render of the component |

### State with `useState`

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);   // [current value, setter]

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

| State rule | Detail |
|---|---|
| **State is a snapshot** | Inside one render, the value never changes, even after calling the setter |
| **Never mutate state** | Create a new object or array instead of changing the old one |
| **Use the updater form** | `setCount((c) => c + 1)` when the new value depends on the old one |
| **Updates are batched** | Several updates in one event cause one re-render |
| **Lazy initial value** | `useState(() => expensiveWork())` runs only once |
| **Reset state with `key`** | Changing a component's `key` makes React create it fresh |

```jsx
// Updating objects and arrays: always create new copies
setUser({ ...user, name: "Grace" });
setItems([...items, newItem]);
setItems(items.filter((item) => item.id !== id));
setItems(items.map((item) => (item.id === id ? { ...item, done: true } : item)));
```

**Derive, do not duplicate.** If a value can be calculated from existing state or props, calculate it during render. Do not store it in another state variable.

```jsx
const [tasks, setTasks] = useState([]);
const remaining = tasks.filter((task) => !task.done).length;   // derived, not stored
```

### Events

```jsx
function Form() {
  function handleSubmit(event) {
    event.preventDefault();          // stop the page from reloading
    console.log("Submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" onClick={(e) => e.stopPropagation()}>Send</button>
    </form>
  );
}
```

Pass a **function**, not a function call: `onClick={handleClick}`, not `onClick={handleClick()}`.

### Conditional rendering

```jsx
function Status({ isLoggedIn, items }) {
  if (!isLoggedIn) return <p>Please log in.</p>;           // early return

  return (
    <div>
      {isLoggedIn ? <p>Welcome back</p> : <p>Welcome</p>}  {/* ternary */}
      {items.length > 0 && <List items={items} />}         {/* and operator */}
    </div>
  );
}
```

**Watch out:** `{count && <Badge />}` renders the number `0` when `count` is `0`. Use `{count > 0 && <Badge />}` instead.

### Lists and keys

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
```

| Key rule | Detail |
|---|---|
| Keys must be **unique among siblings** | Not globally unique |
| Use a **stable id** | From your data, such as a database id |
| Avoid the array index | It causes bugs when the list is reordered, filtered or edited |
| Never generate keys during render | `Math.random()` as a key recreates every item each time |

### Forms

**Controlled inputs:** React state is the single source of truth.

```jsx
function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <label>
      Search
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
    </label>
  );
}
```

| Approach | Use when |
|---|---|
| **Controlled** (`value` plus `onChange`) | You need live validation, formatting or dependent fields |
| **Uncontrolled** (read the value on submit or with a ref) | Simple forms where you only need the final value |
| **Form actions** (React 19) | Submitting data with the `action` prop and handling pending states |
| **Form libraries** (React Hook Form and others) | Large forms with complex validation |

```jsx
// Reading an uncontrolled form on submit
function handleSubmit(event) {
  event.preventDefault();
  const data = Object.fromEntries(new FormData(event.currentTarget));
  console.log(data);
}
```

### Hooks

Hooks are functions that start with `use`. They let function components use state, effects, context and more.

**Rules of Hooks**

| Rule | Detail |
|---|---|
| Call hooks only at the **top level** | Not inside loops, conditions or nested functions |
| Call hooks only from **components or custom hooks** | Not from regular functions |
| Name custom hooks with `use` | For example `useLocalStorage` |

| Hook | Purpose |
|---|---|
| `useState` | Remember a value between renders |
| `useReducer` | State with complex update logic, using a reducer function |
| `useEffect` | Synchronize with something outside React (network, timers, subscriptions) |
| `useLayoutEffect` | Like `useEffect`, but runs before the browser paints (measuring layout) |
| `useRef` | Hold a mutable value that does not cause re-renders, or a DOM element |
| `useContext` | Read a value from a context |
| `useMemo` | Cache the result of an expensive calculation |
| `useCallback` | Cache a function so its identity stays the same |
| `useId` | Generate a unique id for accessibility attributes |
| `useTransition` | Mark a state update as non-urgent so the UI stays responsive |
| `useDeferredValue` | Defer updating a part of the UI |
| `useSyncExternalStore` | Subscribe to an external store |
| `useImperativeHandle` | Customize what a parent can access through a ref |
| `useDebugValue` | Show a label for custom hooks in DevTools |

**React 19 and newer additions** (check [react.dev](https://react.dev/) for the details of your version):

| Hook or API | Purpose |
|---|---|
| `use` | Read a Promise or a context during render, with Suspense |
| `useActionState` | State for the result of a form action |
| `useFormStatus` | Read the pending status of the parent form |
| `useOptimistic` | Show an optimistic UI while an async action is running |
| `useEffectEvent` | Read the latest values inside an effect without re-running it |

### `useEffect` in depth

`useEffect` is for **synchronizing your component with something outside React**. It runs after the component has rendered and committed.

```jsx
import { useEffect, useState } from "react";

function Clock() {
  const [time, setTime] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);   // start
    return () => clearInterval(id);                            // cleanup
  }, []);                                                      // dependencies

  return <p>{time.toLocaleTimeString()}</p>;
}
```

| Dependency array | When the effect runs |
|---|---|
| Omitted | After every render |
| `[]` | After the first render only (and once more in development Strict Mode) |
| `[a, b]` | After the first render, and whenever `a` or `b` changes |

| Effect rule | Detail |
|---|---|
| **Always add a cleanup** | For timers, subscriptions, listeners and requests that must be stopped |
| **List every reactive value you use** | Props, state and values derived from them belong in the dependencies |
| **Use the lint rule** | `eslint-plugin-react-hooks` finds missing dependencies |
| **Each render has its own effect** | The effect sees the values from that render |

**You might not need an effect.** Many effects can be removed:

| Instead of an effect for... | Do this |
|---|---|
| Calculating data from props or state | Calculate it during render |
| Resetting state when a prop changes | Use a `key`, or restructure the state |
| Handling a user event | Put the logic in the event handler |
| Fetching data | Use a data library or framework (see below) |
| Sending a form | Do it in the submit handler or a form action |

### Refs

```jsx
import { useRef } from "react";

function FocusInput() {
  const inputRef = useRef(null);

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

Use refs for DOM access (focus, scroll, measure) and for values that must persist without re-rendering (timer ids, previous values). **Do not read or write `ref.current` during render.** In React 19, function components receive `ref` as a normal prop.

### Context

Context shares a value with a whole subtree without passing props through every level.

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("light");

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeButton() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Theme: {theme}
    </button>
  );
}
```

Context is great for theme, current user and language. Every component that reads a context re-renders when its value changes, so split rarely related data into separate contexts.

### `useReducer`

Use a reducer when state updates are many or follow clear rules.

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

### Custom hooks

A custom hook is a function that starts with `use` and calls other hooks. It lets you reuse **stateful logic** (not state itself) between components.

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);

  return width;
}
```

### Data fetching

| Approach | Notes |
|---|---|
| **`useEffect` with `fetch`** | Fine for learning. You must handle loading, errors, cancellation and race conditions yourself |
| **A data library** (TanStack Query, SWR) | Caching, retries, background refresh and loading states are handled for you |
| **A framework** (Next.js, React Router) | Load data on the server or in route loaders |
| **`use` with Suspense** | Read a promise during render (the promise must come from a cache or a framework) |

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
    return () => controller.abort();   // cancel when the component unmounts or re-runs
  }, []);

  if (status === "loading") return <p>Loading...</p>;
  if (status === "error") return <p>Something went wrong.</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### Suspense and error boundaries

| Tool | Purpose |
|---|---|
| **`Suspense`** | Shows a fallback while a child is loading (lazy components or data) |
| **Error boundary** | Catches rendering errors in its children and shows a fallback |

```jsx
import { Suspense, lazy } from "react";

const Settings = lazy(() => import("./Settings"));   // code splitting

<Suspense fallback={<p>Loading settings...</p>}>
  <Settings />
</Suspense>
```

Error boundaries are written as class components. Most projects use the `react-error-boundary` package instead of writing one by hand.

### State management options

| Need | Tool |
|---|---|
| Local, simple state | `useState` |
| Related values or complex updates | `useReducer` |
| Share a value across a subtree | Context |
| Shared client state in a bigger app | Zustand, Redux Toolkit, Jotai |
| Server data (fetching and caching) | TanStack Query or SWR |
| State in the URL (filters, pages) | The router (search params) |
| Form state | React Hook Form or form actions |

**Rule of thumb:** start with the simplest option and add a library only when the pain is real. Keep state **as local as possible**.

### Routing

| Option | Notes |
|---|---|
| **React Router** | The most common routing library for React web apps |
| **Next.js router** | Built into Next.js (file-based routing) |
| **TanStack Router** | A type-safe router |

### Styling options

| Option | Notes |
|---|---|
| Plain CSS files | Simple and effective |
| CSS Modules | Locally scoped class names (`*.module.css`) |
| Tailwind CSS | Utility classes in your JSX |
| CSS-in-JS (styled-components, Emotion) | Styles written in JavaScript |
| Component libraries (MUI, shadcn/ui, Chakra) | Ready-made accessible components |

### Performance

| Technique | Use it when |
|---|---|
| **Stable keys** | Always, for lists |
| **Keep state local** | Always: state placed too high makes more components re-render |
| **`React.memo`** | A component re-renders often with the same props, and rendering it is expensive |
| **`useMemo` and `useCallback`** | Expensive calculations, or stable props for memoized children |
| **Code splitting** (`lazy` and `Suspense`) | Large routes or rarely used features |
| **Virtualization** (react-window and similar) | Very long lists |
| **`useTransition` and `useDeferredValue`** | Keep the UI responsive during heavy updates |
| **React Compiler** | Automatically adds memoization at build time (check react.dev for the current setup) |
| **Profiling** | Always measure first with React DevTools Profiler |

Do not add `memo`, `useMemo` and `useCallback` everywhere by habit. Measure first, optimize second.

### Strict Mode

`<StrictMode>` is a development-only helper. It renders components twice and runs effects twice to expose impure code and missing cleanups. This is **expected** and does not happen in production.

### Server Components and frameworks

Modern React supports **Server Components**, which render on the server and send less JavaScript to the browser. They are used through frameworks such as Next.js. In a framework that supports them:

| Type | Runs on | Use for |
|---|---|---|
| **Server Component** | The server | Fetching data, reading from a database, large dependencies |
| **Client Component** (`"use client"`) | The browser (and is pre-rendered on the server) | State, effects, events, browser APIs |

If you are just learning, start with a client-side app (Vite), then move to a framework.

### Suggested project structure

```
src/
├── main.jsx              # entry point
├── App.jsx               # root component
├── components/           # reusable UI pieces
├── pages/ or routes/     # screens
├── hooks/                # custom hooks
├── context/              # context providers
├── services/ or api/     # fetch helpers
├── utils/                # pure helper functions
└── assets/               # images, fonts
```

Organize by **feature** when the project grows (for example `features/cart/` containing its components, hooks and API calls).

### Tooling overview

| Tool | Purpose |
|---|---|
| **Vite** | Fast dev server and build tool |
| **React Developer Tools** | Browser extension to inspect components, props, state and performance |
| **ESLint with `eslint-plugin-react-hooks`** | Catches hook mistakes and missing dependencies |
| **Prettier** | Automatic formatting |
| **TypeScript** | Types for props, state and events |
| **Vitest or Jest with React Testing Library** | Test components the way users use them |
| **Storybook** | Build and document components in isolation |

---

<a id="checklist"></a>

## 3. Standard Checklist & Best Practices

### ✅ Core Features

- [ ] JSX syntax and rules
- [ ] Function components and props
- [ ] Composition and the `children` prop
- [ ] State with `useState`
- [ ] Events and controlled forms
- [ ] Conditional rendering
- [ ] Lists and keys
- [ ] `useEffect` and cleanup
- [ ] `useRef` and DOM access
- [ ] Context and `useContext`
- [ ] `useReducer`
- [ ] Custom hooks
- [ ] Data fetching and loading and error states
- [ ] Routing (React Router or a framework)
- [ ] `Suspense`, `lazy` and error boundaries
- [ ] Performance tools (`memo`, `useMemo`, `useCallback`)
- [ ] Testing with React Testing Library
- [ ] Newer APIs: Actions, `use`, `useOptimistic`

### 🛠️ Setup Steps

- [ ] Install [Node.js](https://nodejs.org/) (the LTS version)
- [ ] Install a code editor such as [VS Code](https://code.visualstudio.com/)
- [ ] Create a project: `npm create vite@latest my-app -- --template react`
- [ ] Install dependencies: `cd my-app` then `npm install`
- [ ] Start the dev server: `npm run dev`
- [ ] Install the **React Developer Tools** browser extension
- [ ] Check that ESLint with the React Hooks rules is enabled
- [ ] Optional: add Prettier, React Router and a testing setup

### 📋 Best Practices

**Components & Structure**
- [ ] Use **function components** and hooks
- [ ] Keep components small and focused on one job
- [ ] Name components in `PascalCase`, hooks as `useSomething`, and files to match
- [ ] Define components at the top level, never inside other components
- [ ] Keep components **pure**: no side effects during render
- [ ] Prefer **composition** (children and props) over deep inheritance or copy-paste
- [ ] Extract repeated logic into custom hooks
- [ ] Group files by feature as the project grows

**State & Data**
- [ ] Keep state as **local** as possible, and lift it up only when needed
- [ ] Store the **minimum** state, and derive everything else during render
- [ ] Never mutate state: always create new objects and arrays
- [ ] Use the updater form when the next state depends on the previous one
- [ ] Use `useReducer` when updates become complex
- [ ] Use a data library for server data instead of writing fetch effects by hand
- [ ] Always handle loading, error and empty states
- [ ] Use context for low-frequency shared data, not for fast-changing state

**Hooks & Effects**
- [ ] Follow the Rules of Hooks and enable the ESLint plugin
- [ ] Use effects only to synchronize with external systems
- [ ] Always clean up timers, listeners, subscriptions and requests
- [ ] Do not ignore dependency warnings: fix the cause
- [ ] Do not use effects to calculate data or handle events
- [ ] Never use a hook conditionally

**Lists, Keys & Rendering**
- [ ] Give list items a stable, unique `key` from your data
- [ ] Do not use the array index as a key for lists that can change
- [ ] Avoid `{number && <Component />}`: compare the number to make a boolean
- [ ] Do not define components or generate keys during render

**Performance**
- [ ] Measure with the React DevTools Profiler before optimizing
- [ ] Split large routes with `lazy` and `Suspense`
- [ ] Virtualize very long lists
- [ ] Avoid creating new objects or arrays in props of memoized children
- [ ] Optimize images, and lazy-load below-the-fold content
- [ ] Use production builds for performance tests (`npm run build`)

**Accessibility**
- [ ] Use semantic HTML: `button`, `nav`, `main`, `label`, headings in order
- [ ] Never use a clickable `div` instead of a `button`
- [ ] Connect inputs to labels (`htmlFor` and `id`, or wrap the input in the label)
- [ ] Use `useId` to create unique ids for accessibility attributes
- [ ] Add meaningful `alt` text to images
- [ ] Manage focus when opening and closing dialogs and menus
- [ ] Announce dynamic changes with `aria-live`
- [ ] Make everything usable with the keyboard
- [ ] Test with the `eslint-plugin-jsx-a11y` rules and a screen reader

**Security**
- [ ] React escapes values in JSX by default: keep using `{value}` instead of raw HTML
- [ ] Avoid `dangerouslySetInnerHTML`, and sanitize the HTML with a trusted library if you must use it
- [ ] Never put user-controlled values into `href` or `src` without checking the protocol (block `javascript:` URLs)
- [ ] Never put API keys, passwords or secrets in front-end code: variables like `VITE_` are public in the built app
- [ ] Do not store tokens or sensitive data in `localStorage`
- [ ] Always validate and authorize on the server: client-side checks can be bypassed
- [ ] Run `npm audit` and keep dependencies updated
- [ ] Use HTTPS, and consider a Content Security Policy

**Quality & Testing**
- [ ] Add ESLint and Prettier
- [ ] Test behavior with React Testing Library: click, type and check what the user sees
- [ ] Test custom hooks and important logic
- [ ] Use TypeScript for props and data shapes in larger projects
- [ ] Add an error boundary around major parts of the app
- [ ] Keep dependencies few, and check that each one is maintained

---

<a id="quickstart"></a>

## 4. Quick Start & Boilerplate Code

This starter is a small **task list** built with Vite. It demonstrates components, props, state, controlled forms, lists with keys, derived values, context, a custom hook and `localStorage`.

### Step 1: Create the project

```bash
npm create vite@latest react-starter -- --template react
cd react-starter
npm install
npm run dev
```

Open the local address shown in the terminal. Then replace or add the files below inside `src/`. Delete `index.css` and its import if you do not use it.

### Folder layout

```
src/
├── main.jsx
├── App.jsx
├── App.css
├── components/
│   ├── TaskForm.jsx
│   └── TaskList.jsx
├── context/
│   └── ThemeContext.jsx
└── hooks/
    └── useLocalStorage.js
```

### `src/hooks/useLocalStorage.js`

```jsx
import { useEffect, useState } from "react";

// A custom hook: state that is saved in the browser
export function useLocalStorage(key, initialValue) {
  // Lazy initial state: this function runs only once
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  // Save whenever the value changes
  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // Storage can be unavailable or full: the app keeps working
    }
  }, [key, value]);

  return [value, setValue];
}
```

### `src/context/ThemeContext.jsx`

```jsx
import { createContext, useContext, useEffect } from "react";
import { useLocalStorage } from "../hooks/useLocalStorage";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useLocalStorage("theme", "light");

  // Synchronize with something outside React: the page's root element
  useEffect(() => {
    document.documentElement.dataset.theme = theme;
  }, [theme]);

  const toggleTheme = () =>
    setTheme((current) => (current === "light" ? "dark" : "light"));

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// A custom hook keeps the context easy and safe to use
export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === null) {
    throw new Error("useTheme must be used inside a ThemeProvider");
  }
  return context;
}
```

### `src/components/TaskForm.jsx`

```jsx
import { useState } from "react";

export default function TaskForm({ onAdd }) {
  const [text, setText] = useState("");   // controlled input

  function handleSubmit(event) {
    event.preventDefault();               // stop the page from reloading
    const trimmed = text.trim();
    if (!trimmed) return;
    onAdd(trimmed);                       // tell the parent (data flows up through a function prop)
    setText("");
  }

  return (
    <form onSubmit={handleSubmit} className="task-form">
      <label htmlFor="task-input">New task</label>
      <input
        id="task-input"
        value={text}
        onChange={(event) => setText(event.target.value)}
        autoComplete="off"
      />
      <button type="submit">Add</button>
    </form>
  );
}
```

### `src/components/TaskList.jsx`

```jsx
export default function TaskList({ tasks, onToggle, onDelete }) {
  if (tasks.length === 0) {
    return <p>No tasks here.</p>;          // empty state
  }

  return (
    <ul className="task-list">
      {tasks.map((task) => (
        // key: a stable, unique id from the data
        <li key={task.id} className={task.done ? "done" : ""}>
          <label>
            <input
              type="checkbox"
              checked={task.done}
              onChange={() => onToggle(task.id)}
            />
            <span>{task.text}</span>
          </label>
          <button
            type="button"
            onClick={() => onDelete(task.id)}
            aria-label={`Delete task: ${task.text}`}
          >
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### `src/App.jsx`

```jsx
import { useState } from "react";
import { useLocalStorage } from "./hooks/useLocalStorage";
import { useTheme } from "./context/ThemeContext";
import TaskForm from "./components/TaskForm";
import TaskList from "./components/TaskList";

const FILTERS = ["all", "active", "done"];

export default function App() {
  const [tasks, setTasks] = useLocalStorage("tasks", []);
  const [filter, setFilter] = useState("all");
  const { theme, toggleTheme } = useTheme();

  // Updater functions: the new state is built from the previous state, never by mutating it
  const addTask = (text) =>
    setTasks((current) => [
      ...current,
      { id: crypto.randomUUID(), text, done: false },
    ]);

  const toggleTask = (id) =>
    setTasks((current) =>
      current.map((task) =>
        task.id === id ? { ...task, done: !task.done } : task
      )
    );

  const deleteTask = (id) =>
    setTasks((current) => current.filter((task) => task.id !== id));

  // Derived values: calculated during render, not stored in state
  const visibleTasks = tasks.filter((task) => {
    if (filter === "active") return !task.done;
    if (filter === "done") return task.done;
    return true;
  });
  const remaining = tasks.filter((task) => !task.done).length;

  return (
    <main className="app">
      <header>
        <h1>Task List</h1>
        <button type="button" onClick={toggleTheme}>
          Theme: {theme}
        </button>
      </header>

      <TaskForm onAdd={addTask} />

      <div className="filters" role="group" aria-label="Filter tasks">
        {FILTERS.map((name) => (
          <button
            key={name}
            type="button"
            aria-pressed={filter === name}
            onClick={() => setFilter(name)}
          >
            {name}
          </button>
        ))}
      </div>

      <TaskList
        tasks={visibleTasks}
        onToggle={toggleTask}
        onDelete={deleteTask}
      />

      {/* aria-live announces changes to screen readers */}
      <p aria-live="polite">{remaining} task(s) left</p>
    </main>
  );
}
```

### `src/main.jsx`

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { ThemeProvider } from "./context/ThemeContext";
import App from "./App";
import "./App.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

### `src/App.css`

```css
:root {
  --bg: #ffffff;
  --text: #1f2328;
  --surface: #f6f8fa;
  --primary: #0969da;
  font-family: system-ui, sans-serif;
}

:root[data-theme="dark"] {
  --bg: #0d1117;
  --text: #e6edf3;
  --surface: #161b22;
  --primary: #58a6ff;
}

*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
}

.app {
  max-width: 480px;
  margin: 2rem auto;
  padding: 0 1rem;
}

header, .task-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-form { display: flex; gap: 0.5rem; align-items: center; flex-wrap: wrap; margin: 1rem 0; }
.task-form input { flex: 1; min-width: 160px; }

.filters { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
.filters button[aria-pressed="true"] { background: var(--primary); color: var(--bg); }

.task-list { list-style: none; padding: 0; }
.task-list li { padding: 0.5rem; background: var(--surface); border-radius: 8px; margin-bottom: 0.5rem; }
.task-list li.done span { text-decoration: line-through; opacity: 0.6; }

button:focus-visible, input:focus-visible { outline: 3px solid var(--primary); outline-offset: 2px; }
```

### Step 2: Build for production

```bash
npm run build      # creates the dist/ folder
npm run preview    # test the production build locally
```

**What this starter demonstrates:** function components, props and `children`, `useState` with updater functions, controlled inputs, lists with stable keys, conditional rendering (empty state), derived values, a custom hook (`useLocalStorage`), context (`ThemeProvider` and `useTheme`), `useEffect` for syncing with the outside world, accessible labels, `aria-pressed`, `aria-live`, and `StrictMode`.

---

<a id="resources"></a>

## 5. Official Documentation & Resources

### 📚 Official Documentation

| Resource | Description | Link |
|---|---|---|
| React Documentation | The official docs and learning path | [![React Docs](https://img.shields.io/badge/React-Docs-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/) |
| Learn React | Step-by-step official guide | [![Learn React](https://img.shields.io/badge/React-Learn-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/learn) |
| API Reference | Every hook, component and API | [![Reference](https://img.shields.io/badge/React-API%20Reference-2F81F7?style=for-the-badge)](https://react.dev/reference/react) |
| React Developer Tools | Inspect components and performance | [![DevTools](https://img.shields.io/badge/React-DevTools-F38020?style=for-the-badge)](https://react.dev/learn/react-developer-tools) |
| Vite Documentation | The build tool used in the starter | [![Vite](https://img.shields.io/badge/Vite-Docs-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/guide/) |

### 🎓 Recommended Tutorials

| Resource | Description | Link |
|---|---|---|
| Tutorial: Tic-Tac-Toe | The official hands-on tutorial | [![Tic-Tac-Toe](https://img.shields.io/badge/React-Tic--Tac--Toe%20Tutorial-3FB950?style=for-the-badge)](https://react.dev/learn/tutorial-tic-tac-toe) |
| Thinking in React | How to design a React UI | [![Thinking in React](https://img.shields.io/badge/React-Thinking%20in%20React-3FB950?style=for-the-badge)](https://react.dev/learn/thinking-in-react) |
| You Might Not Need an Effect | When not to use `useEffect` | [![Effects](https://img.shields.io/badge/React-You%20Might%20Not%20Need%20an%20Effect-F38020?style=for-the-badge)](https://react.dev/learn/you-might-not-need-an-effect) |
| React TypeScript Cheatsheet | Typing components, props and hooks | [![React TS](https://img.shields.io/badge/React-TypeScript%20Cheatsheet-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://react-typescript-cheatsheet.netlify.app/) |


### 🧰 Popular Libraries

| Resource | Description | Link |
|---|---|---|
| React Router | Routing for React apps | [![React Router](https://img.shields.io/badge/React%20Router-Docs-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/) |
| TanStack Query | Fetching and caching server data | [![TanStack Query](https://img.shields.io/badge/TanStack%20Query-Docs-FF4154?style=for-the-badge)](https://tanstack.com/query/latest) |
| React Testing Library | Test components like a user | [![Testing Library](https://img.shields.io/badge/Testing%20Library-React-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white)](https://testing-library.com/docs/react-testing-library/intro/) |

### 🎮 Practice Platforms

| Resource | Description | Link |
|---|---|---|
| Frontend Mentor | Real-world UI challenges with designs | [![Frontend Mentor](https://img.shields.io/badge/Frontend%20Mentor-Challenges-3F54A3?style=for-the-badge)](https://www.frontendmentor.io/challenges) |
| freeCodeCamp | Free front-end curriculum | [![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Practice-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/) |

### 🔗 Related Pages

<p align="center">
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/React-Cheat%20Sheet-F38020?style=for-the-badge" alt="React Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/React-Notes-3FB950?style=for-the-badge" alt="React Notes" /></a>
</p>

