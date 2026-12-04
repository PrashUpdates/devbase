# 📝 Vue.js Notes

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
</p>

> Study notes, mental models, common mistakes, practice exercises and mini projects to use alongside the Vue.js docs. These notes target Vue 3 with the Composition API and `<script setup>`.

**Jump to:**
[Key Takeaways](#takeaways) · [Mental Models](#models) · [Common Mistakes](#mistakes) · [Quick Tips](#tips) · [Roadmap](#roadmap) · [Exercises](#exercises) · [Mini Projects](#projects) · [Self-Check](#selfcheck) · [Glossary](#glossary) · [FAQ](#faq)

---

<a id="takeaways"></a>

## 🧠 Key Takeaways

- Vue is a **progressive framework**: use a little of it on one page, or build a whole application with it
- A Vue app is a tree of **components**, usually written as single-file components (`.vue` files) with a template, a script and styles
- **Reactivity is automatic**: change a reactive value and every part of the page that uses it updates
- Use **`ref`** as the default way to create reactive state, and remember `.value` in script (but not in templates)
- Use **`computed`** for values derived from other state, and **`watch`** only for side effects
- **Props flow down, events flow up**: never change a prop inside the child
- Always give `v-for` items a stable, unique **`:key`**, and never put `v-if` and `v-for` on the same element
- Templates are **declarative**: describe what the screen looks like, and let Vue update the DOM
- Move reusable stateful logic into **composables** (`useSomething`)
- Use **Vue Router** for pages and **Pinia** for shared state, and keep state local when you can
- `{{ }}` interpolation is **escaped and safe**: avoid `v-html` with untrusted content
- Route guards and client-side checks improve the experience but **do not protect data**: always authorize on the server
- Handle **loading, error and empty** states, and check `response.ok` after `fetch`
- Never put secrets in front-end code: `VITE_` variables are public in the built app
- Use **Vue DevTools** to inspect components, state and routes

---

<a id="models"></a>

## 🧭 Mental Models

### 1. A component is a small machine with an input and an output

Data comes in through **props**, the component keeps its own **state**, and it talks to its parent through **events**.

```
parent  ──props──▶  component  ──events──▶  parent
                       │
                    own state
```

| Direction | Tool |
|---|---|
| Parent to child | Props |
| Child to parent | Emitted events (`emit`) |
| Two-way for a form field | `v-model` (props and events combined) |
| Skip many levels | Provide and inject, or Pinia |

### 2. Reactivity is tracking, not diffing your code

When your template or a `computed` value **reads** a reactive value, Vue quietly notes: "this part depends on that value". When the value **changes**, Vue re-runs only the parts that depend on it.

```js
import { ref, computed } from "vue";

const count = ref(0);
const double = computed(() => count.value * 2);   // Vue notes: double depends on count

count.value++;                                    // Vue re-computes double and updates the page
```

You do not tell Vue what to update. You change the data, and Vue finds the dependent parts.

### 3. A `ref` is a box with a `.value`

A `ref` wraps a value in an object so Vue can watch it. In **script** you open the box with `.value`. In the **template**, Vue opens it for you.

```vue
<script setup>
import { ref } from "vue";

const count = ref(0);

function increment() {
  count.value++;          // script: use .value
}
</script>

<template>
  <button @click="increment">{{ count }}</button>   <!-- template: no .value -->
</template>
```

| Where | How you read it |
|---|---|
| In `<script>` | `count.value` |
| In `<template>` (top-level refs) | `count` |
| Inside a `reactive` object | `state.count` (no `.value`) |

### 4. `ref` first, `reactive` when it fits

| | `ref` | `reactive` |
|---|---|---|
| Works for | Any value | Objects and arrays only |
| Access in script | `.value` | Direct |
| Replace the whole value | Yes | No (breaks reactivity) |
| Destructuring | Keeps the ref | Loses reactivity unless you use `toRefs` |

Start with `ref` for everything. Reach for `reactive` only when you like grouping related values in one object.

### 5. Derive with `computed`, react with `watch`

```js
// Derived value: use computed (cached, no side effects)
const remaining = computed(() => tasks.value.filter((task) => !task.done).length);

// Side effect: use watch (request, save, log)
watch(query, async (value) => {
  results.value = await search(value);
});
```

| Ask yourself | Use |
|---|---|
| Can I calculate this from other state? | `computed` |
| Do I need to do something when a value changes (network, saving, logging)? | `watch` or `watchEffect` |
| Is it a response to a click or submit? | An event handler |

### 6. You may change reactive state directly

Unlike React, Vue lets you **mutate** reactive state in place. Vue notices the change.

```js
tasks.value.push({ id: crypto.randomUUID(), text: "Learn Vue", done: false });
user.name = "Grace";
task.done = !task.done;
```

This is a big reason Vue feels simple. The rule is not "never mutate", it is "mutate **reactive** state, not plain copies".

### 7. Props are read-only

A child must never change a prop. If it needs the parent to change something, it **emits an event**, or uses `defineModel` for a two-way binding.

```vue
<!-- Child -->
<script setup>
const emit = defineEmits(["add"]);
</script>
<template>
  <button @click="emit('add', 1)">Add</button>
</template>

<!-- Parent -->
<Child @add="handleAdd" />
```

### 8. `v-model` is props and events in disguise

`v-model` on an input is shorthand for binding a value and listening for input events. On a component, `defineModel` does the same.

```vue
<!-- These do the same thing -->
<input v-model="name" />
<input :value="name" @input="name = $event.target.value" />
```

```vue
<!-- A component that supports v-model -->
<script setup>
const model = defineModel();
</script>
<template>
  <input v-model="model" />
</template>
```

### 9. The template is a set of instructions, not HTML

Vue templates look like HTML but are **compiled** into JavaScript at build time. Directives (`v-if`, `v-for`, `v-bind`) are instructions to the compiler.

```
.vue file  →  compiler  →  optimized render function  →  runs in the browser
```

Because the compiler knows your template, it can mark which parts are static and skip them during updates.

### 10. `v-if` removes, `v-show` hides

| | `v-if` | `v-show` |
|---|---|---|
| What it does | Adds or removes the element | Toggles CSS `display` |
| Cost to toggle | Higher | Very low |
| Cost at start | Lower (skipped if false) | Always rendered |
| Use when | The condition rarely changes | The element toggles often |

### 11. Lifecycle: mount, update, unmount

```
setup (script runs)  →  onMounted  →  (state changes)  →  onUpdated  →  onUnmounted
```

| Task | Hook |
|---|---|
| Load initial data, focus an input, touch the DOM | `onMounted` |
| Add a window listener or timer | `onMounted` |
| Remove the listener or timer | `onUnmounted` |

Anything you start, you must stop. Pair every listener and timer with a cleanup.

### 12. Composables are reusable stateful logic

A function named `useSomething` that uses `ref`, `computed`, `watch` and lifecycle hooks can be shared between components. Each component that calls it gets its **own copy** of the state.

```js
// composables/useToggle.js
import { ref } from "vue";

export function useToggle(initial = false) {
  const on = ref(initial);
  const toggle = () => (on.value = !on.value);
  return { on, toggle };
}
```

Call composables **synchronously at the top of `<script setup>`**, so their lifecycle hooks attach to the right component.

### 13. Choose the lightest tool for state

```
Used by one component?                     → ref or reactive
Shared by a parent and a few children?     → props and events
Needed deep in one subtree?                → provide and inject
Shared across the whole app?               → Pinia
Server data (caching, retries)?            → TanStack Query for Vue
Belongs in the URL (filters, page)?        → Vue Router query parameters
```

### 14. Scoped styles stop at the component boundary

`<style scoped>` adds a unique attribute so styles apply only to elements of **this** component (and the root of child components). To reach inside a child, use `:deep()`.

```vue
<style scoped>
.card :deep(.child-title) {
  color: tomato;
}
</style>
```

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Forgetting `.value` in script | Refs need `.value` in script, but not in templates |
| Writing `.value` in the template | Top-level refs are unwrapped automatically |
| Destructuring a `reactive` object and losing updates | Use `toRefs`, or use `ref` instead |
| Replacing a whole `reactive` object (`state = { ... }`) | Change its properties, or use a `ref` |
| Destructuring Pinia state (`const { count } = store`) | Use `storeToRefs(store)` for state and getters |
| Changing a prop inside the child | Emit an event, or use `defineModel` |
| `v-for` with no `:key` | Add a stable, unique `:key` from your data |
| Using the array index as a key for a list that changes | Use a stable id |
| `v-if` and `v-for` on the same element | Filter with a computed value instead |
| Putting complicated logic in the template | Move it into `computed` or functions |
| Using `watch` where `computed` fits | Use `computed` for derived values |
| Using methods for derived data in templates | Methods re-run every render: use `computed` |
| Side effects inside a `computed` getter | Keep computed values pure |
| Passing `count="5"` and getting a string | Use `:count="5"` to pass a number |
| `@click="handler()"` when you wanted to pass the function | Use `@click="handler"`, or `@click="handler(arg)"` on purpose |
| Forgetting to clean up listeners and timers | Remove them in `onUnmounted` |
| Calling a composable after an `await` or inside an event handler | Call it synchronously at the top of `setup` |
| Using a template ref before the component is mounted | Use it in `onMounted` or later |
| Registering lifecycle hooks asynchronously | Register hooks synchronously in `setup` |
| Mutating a `readonly` value or a prop | Create a changed copy, or emit an event |
| Using `v-html` with user content | Avoid it, or sanitize the HTML first |
| Binding user-provided URLs to `href` or `src` unchecked | Validate the protocol and block `javascript:` |
| Using Vue 2 features (`Vue.set`, filters, `$on`) | They were removed in Vue 3 |
| Starting a new project with Vue CLI or Vue 2 | Use `npm create vue@latest` |
| Not handling loading, error and empty states | Always render all three |
| Skipping `response.ok` after `fetch` | `fetch` does not reject on a 404 or 500 |
| Relying on route guards for security | They run in the browser: authorize on the server too |
| Secrets in `VITE_` variables | Anything in front-end code is public: keep secrets on the server |
| Storing tokens in `localStorage` | Prefer secure, `HttpOnly` cookies set by the server |
| A page that works in dev but gives a 404 on refresh in production | With `createWebHistory`, make the server fall back to `index.html` |
| A style not applying to a child element | Scoped styles stop at the child's root: use `:deep()` |
| Overusing global state | Keep state local, and use Pinia only for what is truly shared |

---

<a id="tips"></a>

## 💡 Quick Tips

- Install **Vue DevTools** and learn the Components, Pinia and Performance tabs
- Install the **Vue (Official)** extension in VS Code, and use `vue-tsc` for type checking
- Use `<script setup>`: it is shorter and has better TypeScript support
- Name components in `PascalCase` with multiple words (`UserCard.vue`)
- Use `ref` as your default, and `computed` for anything derived
- Keep template expressions short, and move logic into `computed`
- Use `:key` with a stable id on every `v-for`
- Declare props with types, and declare emits, so components document themselves
- Use `defineModel` for components that need `v-model`
- Use `useId()` for unique ids on form labels (Vue 3.5)
- Use `useTemplateRef()` for template refs (Vue 3.5)
- Props destructuring stays reactive in Vue 3.5: `const { title, size = "md" } = defineProps([...])`
- Use `shallowRef` for large objects that you replace instead of changing deeply
- Use `() => import("./View.vue")` in routes for automatic code splitting
- Use VueUse before writing your own composable: it may already exist
- Use `watchEffect` for quick side effects that depend on several values
- Use `@submit.prevent` on forms, and `v-model.trim` for text inputs
- Use `<style scoped>` by default, and CSS variables for themes
- Use the production build (`npm run build` and `npm run preview`) when checking performance
- Read the official **Style Guide** early: it explains naming and structure
- Check the release notes for Vue 3.6 and **Vapor Mode** before using them in a real project

---

<a id="roadmap"></a>

## 🗺️ Learning Roadmap

Learn **HTML, CSS and JavaScript** first (arrays, objects, destructuring, modules, `async` and `await`). Then work through the stages in order.

**Stage 1: Foundations**
- [ ] Create a project with `npm create vue@latest` and understand the files
- [ ] Single-file components and `<script setup>`
- [ ] Template syntax: interpolation and `v-bind`
- [ ] Events with `v-on` (`@click`) and modifiers
- [ ] Conditional rendering with `v-if` and `v-show`
- [ ] List rendering with `v-for` and `:key`

**Stage 2: Reactivity**
- [ ] `ref` and `.value`
- [ ] `reactive` and its limits
- [ ] `computed` and derived data
- [ ] `watch` and `watchEffect`
- [ ] Class and style bindings
- [ ] Forms with `v-model` and its modifiers

**Stage 3: Components**
- [ ] Props: types, defaults and validation
- [ ] Emitted events and `defineEmits`
- [ ] `v-model` on components with `defineModel`
- [ ] Slots: default, named and scoped
- [ ] Provide and inject
- [ ] Lifecycle hooks and cleanup
- [ ] Template refs

**Stage 4: Reuse and Structure**
- [ ] Composables
- [ ] VueUse and ready-made composables
- [ ] Dynamic and async components
- [ ] Transition and TransitionGroup
- [ ] Teleport and KeepAlive

**Stage 5: Real Applications**
- [ ] Vue Router: routes, params, nested routes, guards, lazy loading
- [ ] Pinia: stores, getters, actions and `storeToRefs`
- [ ] Fetching data with loading, error and empty states
- [ ] TanStack Query for Vue
- [ ] Styling: scoped CSS, CSS Modules, Tailwind
- [ ] Forms and validation

**Stage 6: Quality and Beyond**
- [ ] TypeScript with Vue and `vue-tsc`
- [ ] Testing with Vitest and Vue Test Utils
- [ ] Accessibility in Vue (labels, focus, keyboard, ARIA)
- [ ] Performance: `computed`, lazy loading, `shallowRef`, virtual lists
- [ ] Nuxt for server rendering, SEO and full-stack apps
- [ ] Vapor Mode (Vue 3.6) once you are comfortable and it is stable
- [ ] Deployment and environment variables

---

<a id="exercises"></a>

## 🧪 Practice Exercises

**🟢 Beginner**
- [ ] Display a name and a counter, and add buttons that change them
- [ ] Toggle a paragraph with `v-if`, then do the same with `v-show` and compare in DevTools
- [ ] Render a list of products from an array with `v-for` and a unique `:key`
- [ ] Bind a class to a button so it changes color when it is active
- [ ] Build a text input with `v-model` that shows what you type below it
- [ ] Build a `Greeting` component with a `name` prop and a default value

**🟡 Intermediate**
- [ ] Build a to-do list that can add, complete and delete tasks
- [ ] Add a filter (all, active, done) and a "tasks left" count using `computed`
- [ ] Build a search box that filters a list as you type
- [ ] Build a form with several fields, validation messages and a disabled submit button
- [ ] Build a `Modal` component with a slot and an Escape key listener (with cleanup)
- [ ] Save a to-do list in `localStorage` with a `useLocalStorage` composable
- [ ] Fetch users from a public API and show loading, error and empty states
- [ ] Add Vue Router with a list page, a detail page (`/items/:id`) and a not-found page

**🔴 Challenge**
- [ ] Build a reusable `TextField` component that supports `v-model` and labels with `defineModel` and `useId`
- [ ] Write a `useDebounce` composable and use it in a search box that calls an API
- [ ] Build a shopping cart with a Pinia store that is shared by several pages
- [ ] Add a protected route with a navigation guard, and confirm the server still blocks unauthorized data
- [ ] Build a data table component with sorting and pagination using scoped slots
- [ ] Add transitions to a list with `TransitionGroup`
- [ ] Write tests for a form, checking what the user sees after typing and submitting

---

<a id="projects"></a>

## 🛠️ Mini Projects

| Project | Skills practiced | Level |
|---|---|---|
| Counter and color picker | `ref`, events, class bindings | 🟢 Beginner |
| Tip calculator | `v-model`, `computed`, forms | 🟢 Beginner |
| Flashcards | `v-for`, state, conditional rendering | 🟢 Beginner |
| To-do list | Components, props and events, `localStorage` | 🟡 Intermediate |
| Quiz app | State, computed score, conditional rendering | 🟡 Intermediate |
| Weather app | `fetch`, loading and error states, watchers | 🟡 Intermediate |
| Movie search | Debounce composable, API calls, routing | 🟡 Intermediate |
| Expense tracker | Pinia, forms, charts | 🟡 Intermediate |
| Notes app with tags | Router, Pinia, composables, persistence | 🟡 Intermediate |
| Kanban board | Drag and drop, complex state, Pinia | 🔴 Challenge |
| E-commerce store | Router, Pinia cart, async data, guards | 🔴 Challenge |
| Dashboard with charts | TanStack Query, performance, TypeScript | 🔴 Challenge |

**How to approach each project**

1. Sketch the screen and **break it into components**
2. Build a **static version** first: props and no state
3. Decide the **state**, and where it lives (a component, a composable or a store)
4. Add **events** and update the state
5. Use **`computed`** for anything derived, and watchers only for side effects
6. Add loading, error and empty states
7. Pair every listener and timer with a cleanup
8. Add Vue Router and Pinia only when the app needs them
9. Check accessibility with the keyboard, then add a few tests

---

<a id="selfcheck"></a>

## ✅ Self-Check

You are comfortable with Vue basics if you can:

- [ ] Explain what a single-file component is and what `<script setup>` does
- [ ] Explain the difference between `ref` and `reactive`
- [ ] Use `.value` correctly in script and leave it out in templates
- [ ] Explain the difference between `computed` and `watch`, and choose correctly
- [ ] Explain why a prop must not be changed in the child
- [ ] Pass data down with props and send messages up with events
- [ ] Build a component that supports `v-model` with `defineModel`
- [ ] Use named and scoped slots
- [ ] Explain why `v-for` needs a `:key` and why `v-if` and `v-for` should not share an element
- [ ] Choose between `v-if` and `v-show`
- [ ] Use lifecycle hooks and clean up listeners and timers
- [ ] Write a composable and explain when to call it
- [ ] Set up Vue Router with a dynamic route and a lazy-loaded page
- [ ] Create a Pinia store and explain why `storeToRefs` is needed
- [ ] Fetch data with loading, error and empty states
- [ ] Explain why route guards do not secure data
- [ ] Explain why `v-html` can be dangerous
- [ ] Use Vue DevTools to inspect component state

---

<a id="glossary"></a>

## 📖 Glossary

| Term | Meaning |
|---|---|
| **Component** | A reusable piece of UI with its own template, logic and styles |
| **Single-file component (SFC)** | A `.vue` file that holds a component's template, script and style |
| **`<script setup>`** | The compile-time syntax for writing the Composition API in an SFC |
| **Composition API** | Organizing component logic with functions such as `ref`, `computed` and `watch` |
| **Options API** | Organizing logic with an object of `data`, `methods`, `computed` and so on |
| **Template** | The HTML-like markup of a component |
| **Directive** | A special attribute starting with `v-`, such as `v-if` or `v-for` |
| **Interpolation** | Showing a value in a template with `{{ }}` |
| **Reactivity** | Vue's automatic tracking of data so the page updates when it changes |
| **`ref`** | A reactive container for any value, read and written through `.value` |
| **`reactive`** | A reactive object or array |
| **Computed** | A cached value derived from other reactive values |
| **Watcher** | Code that runs a side effect when reactive data changes |
| **Props** | Read-only inputs passed from a parent to a child |
| **Emit** | A child component sending an event to its parent |
| **`v-model`** | Two-way binding between a form field or component and a value |
| **Slot** | A place in a component where the parent can insert content |
| **Scoped slot** | A slot that receives data from the child component |
| **Provide and inject** | Sharing a value with deeply nested descendants without prop drilling |
| **Prop drilling** | Passing props through many layers that do not use them |
| **Lifecycle hook** | A function that runs at a stage of a component's life (`onMounted`) |
| **Template ref** | A reference to a DOM element or component instance in a template |
| **Composable** | A function named `useSomething` that packages reusable stateful logic |
| **Virtual DOM** | A lightweight description of the UI that Vue compares to update the real DOM |
| **Vapor Mode** | An opt-in Vue 3.6 compilation mode that skips the virtual DOM |
| **Vue Router** | The official routing library |
| **Pinia** | The official state management library |
| **Navigation guard** | A router function that can redirect or cancel navigation |
| **Teleport** | A built-in component that renders content elsewhere in the DOM |
| **KeepAlive** | A built-in component that caches component state when switching views |
| **Nuxt** | A full-stack framework built on Vue for server rendering and more |
| **Vite** | The build tool and dev server used by modern Vue projects |

---

<a id="faq"></a>

## ❓ Frequently Asked Questions

**Is Vue a framework or a library?**
Vue is usually called a progressive framework. The core handles the interface, and official companion libraries (Vue Router, Pinia) cover routing and state when you need them.

**Do I need to learn JavaScript before Vue?**
Yes. Vue is JavaScript. You will use arrays, objects, arrow functions, destructuring, modules and `async` and `await` constantly. Learn those first.

**What is the difference between Vue 2 and Vue 3?**
Vue 3 is the current version, with the Composition API, better performance and better TypeScript support. Vue 2 reached end of life and should not be used for new projects.

**What is the difference between the Options API and the Composition API?**
The Options API groups code by type (`data`, `methods`, `computed`). The Composition API groups code by feature using functions such as `ref` and `computed`. Both work in Vue 3, and the Composition API with `<script setup>` is recommended for new code.

**What is the difference between `ref` and `reactive`?**
`ref` works for any value and needs `.value` in script. `reactive` works only for objects and arrays and needs no `.value`, but it loses reactivity if you replace or destructure it. Start with `ref`.

**Why do I need `.value`?**
A `ref` is an object that wraps your value so Vue can track it. In script you read and write `.value`. In templates, Vue unwraps top-level refs for you.

**What is the difference between `computed` and `watch`?**
`computed` produces a cached value derived from other state. `watch` runs a side effect, such as a request or saving, when something changes. Use `computed` whenever you only need a derived value.

**What is the difference between `v-if` and `v-show`?**
`v-if` adds or removes the element from the DOM. `v-show` keeps the element and toggles CSS `display`. Use `v-show` for things that toggle often.

**Why does `v-for` need a `:key`?**
Keys let Vue identify each item, so it can reuse and reorder elements correctly. Use a stable, unique id from your data, and avoid the array index when the list can change.

**Can I change a prop?**
No. Props flow down and are read-only. If the child needs the parent to change something, emit an event, or use `defineModel` for a two-way binding.

**Can I mutate state directly in Vue?**
Yes, for reactive state. `items.value.push(x)` and `user.name = "x"` both trigger updates. This is different from React.

**Why did my reactive value stop updating?**
Common causes: destructuring a `reactive` object (use `toRefs`), destructuring Pinia state (use `storeToRefs`), replacing a whole `reactive` object, or forgetting `.value` in script.

**What is a composable?**
A function named `useSomething` that uses Vue's reactivity and lifecycle APIs to package reusable logic, such as `useLocalStorage` or `useFetch`. Each component that calls it gets its own state.

**When should I use Pinia?**
When several unrelated components need the same state, such as the current user, a shopping cart or app-wide settings. For state used by one component or a small group, use `ref`, props and events instead.

**What is the difference between Pinia and Vuex?**
Pinia is the official, recommended state management library for Vue 3, with a simpler API and better TypeScript support. Vuex is the older library, and new projects should use Pinia.

**What is `<script setup>`?**
A compile-time shortcut for writing the Composition API in a single-file component. Top-level variables, functions and imports are available in the template automatically, and the code is shorter.

**How do I fetch data in Vue?**
For learning, use `fetch` in `onMounted` or a watcher with loading and error states. For larger apps, use a data library such as TanStack Query for Vue, or the data tools of Nuxt. Always check `response.ok`.

**What is Nuxt?**
A full-stack framework built on Vue. It adds file-based routing, server rendering, SEO support, automatic imports and API routes. Use it when you need server rendering or a full-stack app.

**What is Vapor Mode?**
An opt-in compilation mode introduced in Vue 3.6 that skips the virtual DOM and updates the DOM directly, aiming for a smaller bundle and better performance. It supports a subset of Vue features, so check the release notes and whether 3.6 is stable before using it.

**Do I need TypeScript with Vue?**
No, but it helps a lot in larger projects. Vue has excellent TypeScript support with `<script setup lang="ts">` and `vue-tsc`. Learn Vue first, then add TypeScript.

**Is Vue good for SEO?**
A client-side Vue app is rendered in the browser, which can make SEO harder. For SEO-critical sites, use server rendering or static generation, usually through Nuxt.

**Why does my page show a 404 when I refresh in production?**
With `createWebHistory`, the browser asks the server for a path that only exists in your app. Configure the server to fall back to `index.html` for unknown paths, or use hash history.

**Is it safe to use `v-html`?**
Only with trusted content. Vue escapes `{{ }}` interpolation automatically, but `v-html` inserts raw HTML, so user content can run scripts. Sanitize it, or avoid `v-html`.

**Do route guards secure my data?**
No. They run in the browser and can be bypassed. They are good for redirecting users, but you must always check permissions on the server.

**Is it safe to store an API key in a Vue app?**
No. Everything in the built front-end code, including `VITE_` variables, can be read by anyone. Keep secrets on a server and call that server from your app.

**What should I learn after Vue?**
TypeScript, Vue Router and Pinia in depth, TanStack Query, testing with Vitest, accessibility, and Nuxt. Then build real projects, because that is where it all sticks.