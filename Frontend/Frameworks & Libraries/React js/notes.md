# 📝 React.js Notes

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
</p>

> Study notes, mental models, common mistakes, practice exercises and mini projects to use alongside the React docs.

**Jump to:**
[Key Takeaways](#takeaways) · [Mental Models](#models) · [Common Mistakes](#mistakes) · [Quick Tips](#tips) · [Roadmap](#roadmap) · [Exercises](#exercises) · [Mini Projects](#projects) · [Self-Check](#selfcheck) · [Glossary](#glossary) · [FAQ](#faq)

---

<a id="takeaways"></a>

## 🧠 Key Takeaways

- React builds a user interface from small, reusable **components**
- React is **declarative**: you describe what the screen should look like for the current data, and React updates the page
- **The UI is a function of state**: the same state always produces the same screen
- Data flows **down** through props, and events flow **up** through functions passed as props
- **State is a snapshot**: inside one render, its value never changes
- **Never mutate state**: always create a new object or array
- **Derive values** during render instead of storing duplicates in state
- Use a stable, unique **`key`** for every item in a list, and avoid the array index
- `useEffect` is for **synchronizing with things outside React**, and every effect that starts something needs a cleanup
- Keep state **as local as possible**, and lift it up only when components need to share it
- **Composition** (children and props) is how React reuses UI
- Call hooks only at the **top level** of components and custom hooks
- Always handle **loading, error and empty** states
- Measure with the React DevTools Profiler **before** optimizing
- Never put secrets in front-end code: anything shipped to the browser is public

---

<a id="models"></a>

## 🧭 Mental Models

### 1. The UI is a function of state

Think of a component as a function. You give it data (props and state), and it returns a description of the screen. When the data changes, React calls the function again and updates only what is different.

```
state or props  →  component function  →  JSX (a description of the UI)  →  React updates the DOM
```

You do not write instructions like "find this element and change its text". You change the data, and the screen follows.

### 2. Render and commit are two separate steps

| Step | What happens | Rule |
|---|---|---|
| **Render** | React calls your components to find out what the UI should be | Must be **pure**: no side effects |
| **Commit** | React applies the needed changes to the real DOM | Then effects run |

A render is only a calculation. React may call a component more than once, which is why side effects (network calls, timers, changing outside values) never belong in the render body.

### 3. State is a snapshot

Every render gets its own copy of props and state. Calling a setter does not change the variable in the current render. It asks React for a new render with the new value.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);   // count is 0 in this render, so this asks for 1
    setCount(count + 1);   // still asks for 1
    setCount(count + 1);   // still asks for 1
    // Result: 1, not 3
  }

  function handleClickFixed() {
    setCount((c) => c + 1);   // the updater receives the latest value
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    // Result: 3
  }

  return <button onClick={handleClickFixed}>{count}</button>;
}
```

Use the **updater form** `setX((previous) => ...)` whenever the new value depends on the old one.

### 4. Never mutate, always replace

React compares old and new values to decide whether to re-render. If you change an object or array in place, the reference stays the same and React cannot tell anything changed.

```jsx
// Wrong: changes the existing array
items.push(newItem);
setItems(items);

// Right: creates a new array
setItems([...items, newItem]);
```

| Task | Pattern |
|---|---|
| Add an item | `[...items, newItem]` |
| Remove an item | `items.filter((item) => item.id !== id)` |
| Change an item | `items.map((item) => item.id === id ? { ...item, done: true } : item)` |
| Change an object | `{ ...user, name: "Grace" }` |

### 5. Data down, events up

A parent owns the data and passes it to children through **props**. A child cannot change props. To ask for a change, it calls a **function** that the parent passed down.

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  return <Child count={count} onIncrement={() => setCount((c) => c + 1)} />;
}

function Child({ count, onIncrement }) {
  return <button onClick={onIncrement}>Count: {count}</button>;
}
```

### 6. Lift state up to the nearest common parent

If two components need the same data, move the state to their closest shared parent, and pass it down.

```
Wrong:   <A> has its own copy of state,  <B> has its own copy  →  they disagree
Right:   <Parent> owns state  →  passes it to <A> and <B>  →  they always agree
```

Keep state as local as you can. Lift it only when sharing is needed.

### 7. Derive, do not duplicate

If a value can be calculated from existing state or props, calculate it during render. Storing it as extra state creates two sources of truth that can drift apart.

```jsx
// Wrong: two pieces of state that must be kept in sync
const [tasks, setTasks] = useState([]);
const [remaining, setRemaining] = useState(0);

// Right: one piece of state, one calculated value
const [tasks, setTasks] = useState([]);
const remaining = tasks.filter((task) => !task.done).length;
```

### 8. Keys give items an identity

React uses `key` to remember which list item is which. A stable key lets React keep the right state with the right item when the list is reordered, filtered or edited.

| Key | Result |
|---|---|
| A stable id from your data | Correct behavior |
| The array index | Breaks when the list changes order |
| `Math.random()` | Every item is recreated on every render |

Changing a component's `key` also tells React to treat it as a brand new component, which is a clean way to reset its state.

### 9. Effects synchronize with the outside world

An effect is for connecting your component to something that is **not** React: a timer, a subscription, a browser API, a network connection.

```jsx
useEffect(() => {
  const id = setInterval(tick, 1000);   // start syncing
  return () => clearInterval(id);       // stop syncing (cleanup)
}, []);                                 // when to re-sync
```

| Ask yourself | If yes |
|---|---|
| Can I calculate this during render? | Do not use an effect |
| Is this a response to a user action? | Put it in an event handler |
| Am I connecting to something outside React? | Use an effect, and write a cleanup |

### 10. Composition over configuration

Instead of adding more and more props to one big component, let components accept **children** and compose smaller pieces.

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
  <Avatar />
  <Bio />
</Card>
```

### 11. A controlled input is driven by state

In a controlled input, React state is the single source of truth. The input shows `value` from state, and `onChange` updates the state.

```
user types  →  onChange fires  →  setState(new value)  →  React re-renders  →  input shows the new value
```

### 12. Choose the lightest tool that works

```
Local value in one component?                  → useState
Many related values or many update rules?      → useReducer
Same value needed deep in the tree?            → Context
Data from a server (caching, retries)?         → TanStack Query or SWR
State that belongs in the URL (filters, page)? → router search params
Shared client state in a big app?              → Zustand, Redux Toolkit or Jotai
```

Start simple and add a library only when the pain is real.

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Mutating state directly (`push`, `obj.x = 1`) | Create a new array or object with spread, `map` or `filter` |
| Using the array index as a `key` | Use a stable id from your data |
| `{count && <Badge />}` shows `0` | Write `{count > 0 && <Badge />}` |
| `onClick={handleClick()}` runs during render | Pass the function: `onClick={handleClick}` |
| Defining a component inside another component | Move it to the top level of the file |
| Using `useEffect` to calculate data | Calculate it during render |
| Using an effect to handle a click or submit | Put the logic in the event handler |
| Missing cleanup for timers, listeners or requests | Return a cleanup function from the effect |
| Ignoring the dependency warning | Fix the cause: add the dependency or restructure the code |
| Infinite loop caused by an effect that sets its own dependency | Check the dependencies and add a stop condition |
| Stale value inside a timer or handler | Use the updater form: `setCount((c) => c + 1)` |
| Reading state right after calling the setter | State is a snapshot: use the new value you calculated |
| Copying props into state | Use the prop directly, or derive from it |
| Two pieces of state that must stay in sync | Keep one, and derive the other |
| Putting all state in one global place | Keep state local and lift it up only when needed |
| Conditional hooks (`if (x) useState(...)`) | Call every hook at the top level, every render |
| Calling a state setter during render | Move it into an event handler or effect |
| Fetching in an effect without handling races | Use `AbortController`, or a data library |
| No loading, error or empty state | Always render all three |
| Controlled input without `onChange` | Add `onChange`, or use `defaultValue` for an uncontrolled input |
| An input that switches between uncontrolled and controlled | Give `value` an initial value such as `""`, never `undefined` |
| Clickable `div` instead of `button` | Use a real `button` for actions |
| Input without a label | Connect with `htmlFor` and `id` |
| `dangerouslySetInnerHTML` with user content | Avoid it, or sanitize the HTML first |
| `javascript:` or unchecked URLs in `href` | Validate the protocol of user-provided links |
| Secrets in `VITE_` or other public variables | Keep secrets on the server |
| Wrapping everything in `memo`, `useMemo` and `useCallback` | Measure with the Profiler first |
| Using browser-only values during server render | Read them inside an effect, or mark the component as a client component in your framework |
| Starting new projects with Create React App | It is deprecated: use Vite or a framework |
| Testing implementation details | Test what the user sees and does with React Testing Library |

---

<a id="tips"></a>

## 💡 Quick Tips

- Install **React Developer Tools** and learn the Components and Profiler tabs
- Keep `eslint-plugin-react-hooks` on: it finds hook mistakes and missing dependencies
- Name components in `PascalCase`, hooks as `useSomething`, and event props as `onSomething`
- Keep components small: if a component does two jobs, split it
- Return early for loading, error and empty cases to keep JSX simple
- Use fragments (`<>...</>`) to avoid extra wrapper `div` elements
- Use `useId` to generate unique ids for labels and accessibility attributes
- Move repeated logic into a **custom hook** and give it a clear name
- Use `crypto.randomUUID()` to create ids for new items
- Use optional chaining and defaults for data that may be missing: `user?.name ?? "Guest"`
- Store the **minimum** state, and calculate the rest
- Group files by **feature** as the project grows
- Do not worry about the double render in development: Strict Mode does it on purpose to expose bugs
- Use `key` to reset a component's state on purpose
- Prefer `Link` from your router over plain `<a>` tags for in-app navigation
- Use `React.lazy` and `Suspense` to split large routes
- Test with the **production build** (`npm run build`) when checking performance
- Read the React docs sections **"You Might Not Need an Effect"** and **"Thinking in React"** early
- Check [react.dev](https://react.dev/) for newer features (React 19 and later) before relying on a blog post

---

<a id="roadmap"></a>

## 🗺️ Learning Roadmap

Learn JavaScript first (arrays, objects, destructuring, `async` and `await`, modules). Then work through the stages in order.

**Stage 1: Foundations**
- [ ] Create a project with Vite and understand the files
- [ ] JSX: rules and expressions
- [ ] Function components and props
- [ ] The `children` prop and composition
- [ ] Rendering lists with `map` and `key`
- [ ] Conditional rendering

**Stage 2: State and Interaction**
- [ ] `useState` and the idea of a state snapshot
- [ ] Events and event handlers
- [ ] Updating objects and arrays without mutation
- [ ] Controlled inputs and forms
- [ ] Lifting state up
- [ ] Deriving values instead of storing them

**Stage 3: Hooks and Effects**
- [ ] `useEffect`, dependencies and cleanup
- [ ] `useRef` and DOM access
- [ ] `useContext` and sharing data
- [ ] `useReducer` for complex state
- [ ] Custom hooks
- [ ] Knowing when you do not need an effect

**Stage 4: Real Applications**
- [ ] Fetching data: loading, error and empty states
- [ ] Routing with React Router
- [ ] Data libraries: TanStack Query or SWR
- [ ] Styling: CSS Modules or Tailwind CSS
- [ ] Forms with validation (React Hook Form is a popular choice)
- [ ] Error boundaries, `lazy` and `Suspense`

**Stage 5: Quality and Performance**
- [ ] Accessibility in React (labels, focus, keyboard, ARIA)
- [ ] Testing with Vitest and React Testing Library
- [ ] Profiling with React DevTools
- [ ] `memo`, `useMemo` and `useCallback`, used after measuring
- [ ] TypeScript with React (props, state, events)
- [ ] ESLint and Prettier

**Stage 6: Modern React and Beyond**
- [ ] React 19 features: Actions, `useActionState`, `useOptimistic`, `use`
- [ ] Server Components and server rendering through a framework
- [ ] Next.js or React Router framework mode
- [ ] State management libraries for larger apps
- [ ] Deployment and environment variables

---

<a id="exercises"></a>

## 🧪 Practice Exercises

**🟢 Beginner**
- [ ] Build a `Greeting` component that takes a `name` prop and shows a default if it is missing
- [ ] Build a `Button` component with `label` and `variant` props
- [ ] Render a list of products from an array, with a unique key for each
- [ ] Build a counter with increment, decrement and reset buttons
- [ ] Show or hide a paragraph with a toggle button
- [ ] Build a profile card component that uses `children`

**🟡 Intermediate**
- [ ] Build a to-do list that can add, complete and delete tasks
- [ ] Build a search box that filters a list as you type
- [ ] Build a form with several fields, using a single state object and one change handler
- [ ] Add a filter (all, active, done) to a to-do list using a derived value
- [ ] Save a to-do list in `localStorage` with a custom `useLocalStorage` hook
- [ ] Fetch users from a public API and show loading, error and empty states
- [ ] Build a light and dark theme switch with context
- [ ] Build an accordion where only one section is open at a time

**🔴 Challenge**
- [ ] Build a modal that closes with the Escape key and returns focus to the button that opened it
- [ ] Write a `useDebounce` hook and use it in a search box that calls an API
- [ ] Build a multi-step form wizard with `useReducer`
- [ ] Build a shopping cart with context and a reducer, shared by several pages
- [ ] Build an infinite scroll list with `IntersectionObserver`
- [ ] Add routing with a list page, a detail page (`/items/:id`) and a not-found page
- [ ] Write tests for a form, checking what the user sees after typing and submitting

---

<a id="projects"></a>

## 🛠️ Mini Projects

| Project | Skills practiced | Level |
|---|---|---|
| Counter and color picker | Props, `useState`, events | 🟢 Beginner |
| Tip calculator | Controlled inputs, derived values | 🟢 Beginner |
| Flashcards | Lists, state, conditional rendering | 🟢 Beginner |
| To-do list | State, lists, forms, `localStorage` | 🟡 Intermediate |
| Quiz app | State, derived score, conditional rendering | 🟡 Intermediate |
| Weather app | `fetch`, effects, loading and error states | 🟡 Intermediate |
| Movie search | Debounce, API calls, routing | 🟡 Intermediate |
| Expense tracker | `useReducer`, forms, charts | 🟡 Intermediate |
| Notes app with search and tags | Context, custom hooks, persistence | 🟡 Intermediate |
| Shopping cart | Context and reducer, routing, derived totals | 🔴 Challenge |
| Kanban board | Complex state, drag and drop, persistence | 🔴 Challenge |
| Dashboard with charts | Data fetching, TanStack Query, performance | 🔴 Challenge |

**How to approach each project**

1. Sketch the screen and **break it into components**
2. Build a **static version** first: props only, no state
3. Decide the **minimum state**, and where it should live
4. Add **events** and update the state without mutation
5. Add loading, error and empty states
6. Add effects only for real outside-world needs, with a cleanup
7. Extract repeated logic into custom hooks
8. Check accessibility with the keyboard, then add a few tests

---

<a id="selfcheck"></a>

## ✅ Self-Check

You are comfortable with React basics if you can:

- [ ] Explain what a component is and why its name starts with a capital letter
- [ ] Explain the difference between props and state
- [ ] Explain why state is called a snapshot, and fix a counter that only increases by one
- [ ] Update an object and an array in state without mutating them
- [ ] Explain why keys are needed and why the index is a poor key
- [ ] Build a controlled form with several fields
- [ ] Explain when to use `useEffect`, and when not to
- [ ] Write an effect with a cleanup and the correct dependencies
- [ ] Explain the Rules of Hooks
- [ ] Share state between two components by lifting it up
- [ ] Use context for shared data, and explain its re-render behavior
- [ ] Choose between `useState` and `useReducer`
- [ ] Write a custom hook
- [ ] Fetch data with loading, error and empty states
- [ ] Explain the difference between render and commit
- [ ] Use React DevTools to inspect state and find unnecessary renders
- [ ] Explain why putting secrets in front-end code is unsafe

---

<a id="glossary"></a>

## 📖 Glossary

| Term | Meaning |
|---|---|
| **Component** | A function that returns JSX and describes a piece of the UI |
| **JSX** | A syntax extension that looks like HTML inside JavaScript |
| **Props** | Read-only inputs passed from a parent to a child component |
| **State** | Data that a component remembers between renders |
| **Hook** | A function starting with `use` that lets components use React features |
| **Render** | React calling your components to find out what the UI should look like |
| **Commit** | React applying the changes to the real DOM |
| **Re-render** | A component running again because its state or props changed |
| **Virtual DOM** | A lightweight in-memory description of the UI that React compares between renders |
| **Reconciliation** | React's process of comparing two renders and finding what changed |
| **Declarative** | Describing the result you want, not the steps to get there |
| **Pure component** | One that always returns the same output for the same props and state, with no side effects |
| **Side effect** | Anything that reaches outside the component: network, timers, DOM, storage |
| **Effect** | Code run with `useEffect` after rendering to sync with the outside world |
| **Cleanup function** | The function an effect returns to stop what it started |
| **Dependency array** | The list of values an effect depends on |
| **Key** | A unique, stable identifier React uses to track list items |
| **Controlled component** | A form input whose value is driven by React state |
| **Uncontrolled component** | A form input that keeps its own value, read through a ref or on submit |
| **Lifting state up** | Moving state to the nearest common parent so children can share it |
| **Prop drilling** | Passing props through many layers that do not use them |
| **Context** | A way to share a value with a whole subtree without prop drilling |
| **Reducer** | A pure function that takes the current state and an action and returns the next state |
| **Custom hook** | Your own function starting with `use` that reuses stateful logic |
| **Ref** | A mutable container that does not trigger re-renders, often holding a DOM node |
| **Memoization** | Caching a result so it is not recalculated or re-rendered needlessly |
| **Suspense** | A component that shows a fallback while its children are loading |
| **Error boundary** | A component that catches rendering errors in its children |
| **Strict Mode** | A development helper that renders twice and runs effects twice to expose bugs |
| **Hydration** | React attaching event handlers to server-rendered HTML in the browser |
| **Server Component** | A component that renders on the server and sends no component code to the browser |
| **Client Component** | A component that runs in the browser and can use state, effects and events |
| **Fragment** | `<>...</>`: a wrapper that adds no element to the page |

---

<a id="faq"></a>

## ❓ Frequently Asked Questions

**Is React a framework or a library?**
React is a library focused on building user interfaces. It does not include routing or data fetching by default. Frameworks such as Next.js build on React and add those features.

**Do I need to learn JavaScript before React?**
Yes. React is JavaScript. You will use arrays, objects, destructuring, arrow functions, modules and `async` and `await` constantly. Learn those first.

**What is JSX, and is it HTML?**
JSX is a syntax that looks like HTML but is compiled into JavaScript. It has differences: `className` instead of `class`, `htmlFor` instead of `for`, `camelCase` attributes, and every tag must be closed.

**What is the difference between props and state?**
Props are inputs that a parent passes in, and the component cannot change them. State is data the component owns and can change with its setter function. Changing either causes a re-render.

**Why can't I change state directly?**
React decides whether to re-render by comparing old and new values. If you mutate an object or array in place, the reference stays the same and React sees no change. Create a new object or array instead.

**Why does my state not update right after calling the setter?**
State is a snapshot for the current render. The setter schedules a new render with the new value, so the variable in the current function still holds the old value. Use the new value you calculated, or the updater form `setX((previous) => ...)`.

**Why do I need `key` in lists?**
Keys let React identify each item, so it can keep the right state and DOM with the right item when the list changes. Use a stable unique id from your data.

**What is the difference between `useEffect` and an event handler?**
An event handler runs because the user did something, such as a click. An effect runs because the component rendered and needs to sync with something outside React. If the code is a response to an action, use an event handler.

**Why does my effect run twice in development?**
In Strict Mode, React runs effects an extra time in development to expose missing cleanups and impure code. It does not happen in production builds. If the double run causes a problem, your effect probably needs a cleanup.

**What does the dependency array do?**
It tells React when to re-run the effect. An empty array runs it after the first render. A list of values runs it again whenever one of them changes. No array runs it after every render. Include every reactive value that the effect uses.

**What is the difference between `useMemo` and `useCallback`?**
`useMemo` caches a calculated value. `useCallback` caches a function. Both only matter when an expensive calculation or a memoized child is involved. Measure before using them.

**Should I wrap everything in `memo`?**
No. Memoization has its own cost and makes code harder to read. Use it for components that re-render often with the same props and are expensive to render, and only after measuring.

**What is the difference between controlled and uncontrolled inputs?**
A controlled input gets its value from React state and updates it through `onChange`. An uncontrolled input keeps its own value, which you read with a ref or from `FormData` on submit. Use controlled inputs for live validation or dependent fields.

**When should I use context, and when a state library?**
Context is great for values that change rarely and are needed in many places, such as theme or the current user. For frequently changing, shared client state in a large app, or for server data, use a state library or a data library.

**What is prop drilling?**
Passing a prop through several components that do not use it, just to reach a deep child. Fix it with composition (passing children), context, or by keeping the state closer to where it is used.

**Do I need Redux?**
Usually not at the start. `useState`, `useReducer` and context cover many apps. Use a library like Redux Toolkit or Zustand when shared state becomes large and hard to manage.

**How should I fetch data in React?**
For learning, `fetch` inside `useEffect` with loading and error states works. For real applications, use a data library such as TanStack Query or SWR, or the data loading features of your framework. Always check `response.ok`.

**What is the difference between React and React Native?**
React builds user interfaces for the web. React Native uses the same ideas (components, props, state, hooks) to build native mobile apps for iOS and Android.

**What are Server Components?**
Components that render on the server and send less JavaScript to the browser. They are used through frameworks such as Next.js. Components that need state, effects or browser events are Client Components.

**Do I need TypeScript with React?**
No, but it is very helpful. Typed props, state and events catch many mistakes early. Learn React first, then add TypeScript.

**Is Create React App still used?**
It is deprecated. For new projects, use Vite for a client-side app, or a framework such as Next.js for server rendering and routing.

**Is it safe to store an API key in a React app?**
No. Everything in the built front-end code, including variables like `VITE_API_KEY`, can be read by anyone. Keep secrets on a server and call that server from your app.

**Why do I see "Invalid hook call"?**
Common causes: a hook is used outside a function component or custom hook, a hook is called inside a condition or loop, or two copies of React are installed. Check that every hook is at the top level of a component.

**How do I prevent unnecessary re-renders?**
First measure with the React DevTools Profiler. Then keep state local, split large components, pass stable props, and use `memo`, `useMemo` and `useCallback` where they help. Most apps do not need much of this.

**What should I learn after React?**
TypeScript, a data library (TanStack Query), a framework (Next.js), testing with React Testing Library, and accessibility. Then build real projects, because that is where it all sticks.