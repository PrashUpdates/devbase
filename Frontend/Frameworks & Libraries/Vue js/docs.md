# 💚 Vue.js Documentation

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A complete guide to Vue.js: what it is, how reactivity and components work, routing, state management, best practices and a ready-to-use starter project.

## 📑 Contents

| # | Section | What's inside |
|---|---|---|
| 1 | [Executive Summary & Use Cases](#summary) | What Vue is and when to use it |
| 2 | [Core Concepts & Architecture](#concepts) | Single-file components, templates, reactivity, components, lifecycle, routing, state, performance |
| 3 | [Standard Checklist & Best Practices](#checklist) | Features, setup steps, performance, accessibility and security tips |
| 4 | [Quick Start & Boilerplate Code](#quickstart) | A small, commented starter project with Vite |
| 5 | [Official Documentation & Resources](#resources) | Verified docs, tutorials and practice platforms |

---

<a id="summary"></a>

## 1. Executive Summary & Use Cases

**Vue** (pronounced "view") is a free, open-source JavaScript framework for building user interfaces. It was created by Evan You and is maintained by a large community. Vue is **progressive**: you can add it to one part of an existing page, or build a whole single-page application with it.

Vue builds the interface from **components**, usually written as **single-file components** (`.vue` files) that keep a component's template, logic and styles together. Its **reactivity system** tracks which data each part of the page uses, so when data changes, only the affected parts update.

**Primary purpose:** build interactive, data-driven interfaces with a gentle learning curve and clear structure.

| Idea | Meaning |
|---|---|
| **Component-based** | The UI is split into reusable pieces |
| **Declarative templates** | HTML-like templates describe what the screen shows for the current data |
| **Fine-grained reactivity** | Vue knows exactly which data each part of the page depends on |
| **Progressive** | Use as little or as much of the framework as you need |
| **Single-file components** | Template, script and style live in one `.vue` file |

### The Vue ecosystem

| Tool | Purpose |
|---|---|
| **Vite** | Fast development server and build tool (the official default) |
| **Vue Router** | Official routing library |
| **Pinia** | Official state management library |
| **Vitest and Vue Test Utils** | Testing |
| **Vue DevTools** | Inspect components, state and performance |
| **Nuxt** | Full-stack framework built on Vue (server rendering, routing, data) |
| **VueUse** | A large collection of ready-made composables |

### Vue compared with React

| | Vue | React |
|---|---|---|
| **Type** | A framework with official companion libraries | A UI library |
| **Templates** | HTML-like templates with directives | JSX (JavaScript with markup) |
| **Reactivity** | Automatic tracking: change state and the page updates | Explicit state updates with setters |
| **Changing state** | You can mutate reactive state directly | You create new values and never mutate |
| **Official router and store** | Yes: Vue Router and Pinia | No: you choose libraries |
| **Learning curve** | Gentle | Medium |

### When to use it

| Use it when | Example |
|---|---|
| You want a gentle learning curve | Teams new to front-end frameworks |
| You are enhancing an existing page | Add an interactive widget to a server-rendered site |
| You are building a single-page app | Dashboards, admin panels, internal tools |
| You want clear conventions and official libraries | Routing and state management that work together |
| You need server rendering and SEO | Nuxt with Vue |

### When something simpler may be better

| Situation | Consider |
|---|---|
| A static page with a tiny bit of interactivity | Plain HTML, CSS and JavaScript |
| A team already standardized on another framework | Stay consistent with that choice |

> **Note on versions:** this page targets **Vue 3**. At the time of writing, **3.5** is the stable line and **3.6**, which adds opt-in **Vapor Mode**, is in its release-candidate phase. **Vue 2 reached end of life** and should not be used for new projects. Check [vuejs.org](https://vuejs.org/) and the [release notes](https://github.com/vuejs/core/releases) for the latest version.

---

<a id="concepts"></a>

## 2. Core Concepts & Architecture

### How Vue works

1. You write **components**, usually as `.vue` files
2. The compiler turns each template into an optimized **render function** at build time
3. Your state is made **reactive**: Vue tracks which parts of the page read each value
4. When a value changes, Vue re-runs only the parts that depend on it
5. The render function produces a lightweight **virtual DOM** description, and Vue patches the real DOM with the differences

```
reactive state changes  →  dependent render runs again  →  virtual DOM compared  →  minimal DOM updates
```

| Piece | Role |
|---|---|
| **Compiler** | Converts templates to JavaScript at build time, with many optimizations |
| **Reactivity system** | Tracks reads and notifies when values change |
| **Renderer** | Applies changes to the DOM |

**Vapor Mode** (Vue 3.6, opt-in) is an alternative compilation mode that skips the virtual DOM and updates the DOM directly. See the Vapor Mode section below.

### Ways to use Vue

| Approach | Best for |
|---|---|
| **CDN (no build step)** | Quick experiments and adding Vue to an existing page |
| **Vite single-page app** (`create-vue`) | Most new applications |
| **Nuxt** | Full-stack apps with server rendering, SEO and file-based routing |
| **Embedded in an existing site** | Enhancing parts of a server-rendered page |

### Project setup

```bash
npm create vue@latest
```

This runs `create-vue`, the official scaffolding tool, and asks which optional features you want (TypeScript, Vue Router, Pinia, Vitest, ESLint, Prettier). If you are unsure, answer No to each. Then:

```bash
cd your-project-name
npm install
npm run dev
```

| Requirement | Detail |
|---|---|
| Node.js | A current LTS version. The exact minimum is listed on the Quick Start page of vuejs.org and changes with `create-vue` versions (recent docs list Node 22.18 or 24.12 and later, older ones 20.19 or later) |
| Editor | VS Code with the official **Vue (Official)** extension |
| Browser | A modern browser. Vue 3 does not support Internet Explorer |

| Script | What it does |
|---|---|
| `npm run dev` | Starts the dev server with hot reload |
| `npm run build` | Creates the production build in `dist/` |
| `npm run preview` | Serves the production build locally |

### Project structure

```
my-app/
├── index.html              # the single HTML page
├── src/
│   ├── main.js             # entry point: creates and mounts the app
│   ├── App.vue             # root component
│   ├── components/         # reusable components
│   ├── views/              # route-level pages (with Vue Router)
│   ├── router/             # route definitions
│   ├── stores/             # Pinia stores
│   ├── composables/        # reusable stateful logic (useSomething)
│   └── assets/             # CSS, images, fonts
├── public/                 # static files copied as they are
├── vite.config.js          # build configuration
└── package.json
```

```js
// src/main.js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

### Single-file components (SFC)

A `.vue` file holds one component in up to three blocks.

```vue
<script setup>
import { ref } from "vue";

const count = ref(0);
</script>

<template>
  <button class="counter" @click="count++">Clicked {{ count }} times</button>
</template>

<style scoped>
.counter {
  padding: 0.5rem 1rem;
}
</style>
```

| Block | Purpose |
|---|---|
| `<script setup>` | The component's logic: the recommended way to use the Composition API |
| `<template>` | The HTML-like markup, with directives and interpolation |
| `<style scoped>` | CSS that applies only to this component |

Everything declared at the top level of `<script setup>` (variables, functions, imports) is automatically available in the template.

### Template syntax

```vue
<template>
  <p>{{ message }}</p>                       <!-- text interpolation -->
  <p>{{ count * 2 }}</p>                     <!-- any single JavaScript expression -->
  <a :href="url">Link</a>                    <!-- v-bind shorthand: bind an attribute -->
  <button @click="save">Save</button>        <!-- v-on shorthand: listen to an event -->
  <input v-model="name" />                   <!-- two-way binding -->
</template>
```

**Directives** are special attributes that start with `v-`.

| Directive | Purpose |
|---|---|
| `v-bind` (or `:`) | Bind an attribute or prop to a value: `:src="imageUrl"` |
| `v-on` (or `@`) | Listen to events: `@click="handler"` |
| `v-model` | Two-way binding for form inputs and components |
| `v-if`, `v-else-if`, `v-else` | Render an element only when a condition is true |
| `v-show` | Show or hide an element with CSS (`display`) |
| `v-for` | Render a list: `v-for="item in items" :key="item.id"` |
| `v-slot` (or `#`) | Define or receive slot content |
| `v-html` | Insert raw HTML (**dangerous with untrusted content**) |
| `v-text` | Set the text content |
| `v-once` | Render once and never update |
| `v-memo` | Skip updates unless the listed values change |
| `v-pre` | Skip compilation, show the raw text |

### Reactivity fundamentals

```js
import { ref, reactive, computed } from "vue";

// ref: for any value (primitives and objects)
const count = ref(0);
count.value++;                            // use .value in JavaScript

// reactive: for objects and arrays
const user = reactive({ name: "Ada", tags: [] });
user.name = "Grace";                      // no .value needed

// computed: a value calculated from other reactive values (cached)
const double = computed(() => count.value * 2);
```

| Rule | Detail |
|---|---|
| **`.value` in script, not in templates** | Refs at the top level of a template are unwrapped automatically |
| **`ref` is the safe default** | It works for every type and can be replaced as a whole |
| **`reactive` has limits** | It works only for objects, and replacing the whole object or destructuring it loses reactivity |
| **Use `toRefs` to destructure** | `const { name } = toRefs(user)` keeps the connection |
| **You can mutate directly** | `user.name = "x"`, `items.value.push(item)` all trigger updates |
| **Computed values are cached** | They re-run only when a dependency changes, so prefer them to methods for derived data |
| **Computed getters should be pure** | No side effects and no changing other state inside them |
| **`shallowRef` for big data** | It tracks only the `.value` replacement, not deep changes: good for large objects |

```js
// Derive instead of duplicating
const tasks = ref([]);
const remaining = computed(() => tasks.value.filter((task) => !task.done).length);
```

### Watchers

Use a watcher to run **side effects** in response to state changes (network requests, saving, logging).

```js
import { ref, watch, watchEffect } from "vue";

const query = ref("");

// watch: run a callback when a specific source changes
watch(query, async (newValue, oldValue) => {
  results.value = await search(newValue);
});

// Watch a property of a reactive object with a getter
watch(() => props.id, (id) => loadUser(id), { immediate: true });

// watchEffect: runs immediately and tracks whatever it reads
watchEffect(() => {
  document.title = `Results for ${query.value}`;
});
```

| Option | Meaning |
|---|---|
| `immediate: true` | Run the callback right away, not only on changes |
| `deep: true` | Also react to nested changes in an object |
| `flush: "post"` | Run after the DOM has updated |
| `once: true` | Run the callback only once |
| Cleanup | The callback receives an `onCleanup` function (and Vue 3.5 adds `onWatcherCleanup`) to cancel stale work |

**Prefer `computed` over `watch`** when you only need a derived value. Use watchers for side effects.

### Class and style bindings

```vue
<template>
  <div :class="{ active: isActive, 'text-danger': hasError }">Object syntax</div>
  <div :class="[baseClass, isActive ? 'active' : '']">Array syntax</div>
  <div :style="{ color: textColor, fontSize: size + 'px' }">Inline style</div>
</template>
```

### Conditional and list rendering

```vue
<template>
  <p v-if="status === 'loading'">Loading...</p>
  <p v-else-if="status === 'error'" role="alert">Something went wrong.</p>
  <ul v-else>
    <li v-for="todo in todos" :key="todo.id">{{ todo.text }}</li>
  </ul>

  <p v-show="isVisible">Toggled with CSS</p>
</template>
```

| Topic | Rule |
|---|---|
| **`v-if` versus `v-show`** | `v-if` adds or removes the element (better when rarely toggled). `v-show` only toggles `display` (better when toggled often) |
| **Always use `:key` with `v-for`** | A stable, unique id from your data, not the array index when the list can change |
| **Do not combine `v-if` and `v-for` on the same element** | Filter the list with a computed value instead |
| **`v-for` on a number or object** | `v-for="n in 5"` and `v-for="(value, key) in object"` also work |

### Events and forms

```vue
<script setup>
import { ref } from "vue";

const name = ref("");
const agree = ref(false);
const color = ref("red");

function submit() {
  console.log(name.value, agree.value, color.value);
}
</script>

<template>
  <form @submit.prevent="submit">
    <label for="name">Name</label>
    <input id="name" v-model.trim="name" />

    <label><input type="checkbox" v-model="agree" /> I agree</label>

    <select v-model="color" aria-label="Color">
      <option value="red">Red</option>
      <option value="blue">Blue</option>
    </select>

    <button type="submit">Send</button>
  </form>
</template>
```

| Modifier | Meaning |
|---|---|
| `@submit.prevent` | Call `event.preventDefault()` |
| `@click.stop` | Stop event bubbling |
| `@click.once` | Run the handler only once |
| `@keyup.enter` | Only when the Enter key is pressed |
| `v-model.trim` | Trim whitespace |
| `v-model.number` | Convert the value to a number |
| `v-model.lazy` | Update on `change` instead of `input` |

### Components: props, events and slots

**Props** pass data down. **Events** pass messages up.

```vue
<!-- UserCard.vue (child) -->
<script setup>
// With Vue 3.5, props can be destructured and stay reactive
const { name, role = "guest" } = defineProps({
  name: { type: String, required: true },
  role: String,
});

const emit = defineEmits(["select"]);
</script>

<template>
  <article>
    <h2>{{ name }} ({{ role }})</h2>
    <button type="button" @click="emit('select', name)">Select</button>
  </article>
</template>
```

```vue
<!-- Parent -->
<script setup>
import UserCard from "./UserCard.vue";

function onSelect(name) {
  console.log("Selected", name);
}
</script>

<template>
  <UserCard name="Ada" role="admin" @select="onSelect" />
</template>
```

| Rule | Detail |
|---|---|
| **One-way data flow** | Props flow down. Never change a prop inside the child: emit an event instead |
| **Declare props and emits** | `defineProps` and `defineEmits` document the component and enable checks |
| **Prop names** | `camelCase` in script, `kebab-case` or `camelCase` in templates |
| **Pass non-strings with `:`** | `:count="5"`, `:user="user"`, since `count="5"` is a string |
| **Boolean props** | `<Modal open />` means `open` is `true` |
| **Event names** | Emit with `camelCase`, listen with `@kebab-case` or `@camelCase` |

**`v-model` on a component** with `defineModel` (Vue 3.4 and later):

```vue
<!-- CustomInput.vue -->
<script setup>
const model = defineModel();
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<CustomInput v-model="name" />
```

**Slots** let a parent pass content into a child.

```vue
<!-- Card.vue -->
<template>
  <section class="card">
    <header><slot name="header">Default title</slot></header>
    <slot />                                         <!-- default slot -->
    <footer><slot name="footer" /></footer>
  </section>
</template>
```

```vue
<Card>
  <template #header><h2>Profile</h2></template>
  <p>Main content goes in the default slot.</p>
  <template #footer>Footer content</template>
</Card>
```

```vue
<!-- Scoped slot: the child shares data with the slot content -->
<!-- List.vue -->
<slot v-for="item in items" :key="item.id" :item="item" />

<!-- Usage -->
<List :items="users">
  <template #default="{ item }">{{ item.name }}</template>
</List>
```

### Provide and inject

Share data with deeply nested descendants without passing props through every level.

```js
// In an ancestor
import { provide, ref } from "vue";
const theme = ref("light");
provide("theme", theme);

// In any descendant
import { inject } from "vue";
const theme = inject("theme", "light");     // the second argument is the default
```

For app-wide shared state, **Pinia** is usually a better choice.

### Other component features

| Feature | Use |
|---|---|
| **Attribute fallthrough** | Attributes and listeners not declared as props go to the root element automatically (`$attrs`) |
| **Dynamic components** | `<component :is="currentView" />` switches components |
| **Async components** | `defineAsyncComponent(() => import("./Heavy.vue"))` loads code only when needed |
| **`defineExpose`** | Choose what a parent can access through a template ref |
| **`useId()`** | Generate unique ids for accessibility attributes (Vue 3.5) |
| **Teleport** | `<Teleport to="body">` renders content elsewhere in the DOM, for example a modal |
| **KeepAlive** | `<KeepAlive>` keeps a component's state when it is switched out |
| **Suspense** | An experimental way to handle async dependencies: check the docs before using it |

### Lifecycle hooks

Every component goes through a lifecycle. With `<script setup>`, the `setup` code itself replaces `beforeCreate` and `created`.

| Hook | When it runs |
|---|---|
| `onBeforeMount` | Before the component is added to the DOM |
| `onMounted` | After the component is mounted: the place for DOM access and initial loading |
| `onBeforeUpdate` | Before the DOM updates because of a state change |
| `onUpdated` | After the DOM has updated |
| `onBeforeUnmount` | Before the component is removed |
| `onUnmounted` | After removal: clean up timers, listeners and subscriptions |
| `onErrorCaptured` | When an error from a descendant is caught |
| `onActivated`, `onDeactivated` | When a `<KeepAlive>` component is shown or hidden |

```js
import { onMounted, onUnmounted, ref } from "vue";

const width = ref(window.innerWidth);
const update = () => (width.value = window.innerWidth);

onMounted(() => window.addEventListener("resize", update));
onUnmounted(() => window.removeEventListener("resize", update));   // always clean up
```

### Template refs

```vue
<script setup>
import { onMounted, useTemplateRef } from "vue";

const input = useTemplateRef("search");     // Vue 3.5 and later

onMounted(() => input.value?.focus());
</script>

<template>
  <input ref="search" />
</template>
```

The ref is `null` until the component is mounted, so access it inside `onMounted` or other later code.

### Composables

A **composable** is a function (named `useSomething`) that uses Vue's reactivity and lifecycle APIs to package and reuse **stateful logic**.

```js
// composables/useWindowWidth.js
import { onMounted, onUnmounted, ref } from "vue";

export function useWindowWidth() {
  const width = ref(window.innerWidth);
  const update = () => (width.value = window.innerWidth);

  onMounted(() => window.addEventListener("resize", update));
  onUnmounted(() => window.removeEventListener("resize", update));

  return { width };
}
```

```vue
<script setup>
import { useWindowWidth } from "./composables/useWindowWidth";
const { width } = useWindowWidth();
</script>
```

Call composables **synchronously at the top of `<script setup>`**, so lifecycle hooks attach to the right component. The **VueUse** library provides many ready-made composables.

### Built-in animation components

```vue
<template>
  <Transition name="fade">
    <p v-if="show">Hello</p>
  </Transition>
</template>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

| Component | Use |
|---|---|
| `<Transition>` | Animate one element entering or leaving |
| `<TransitionGroup>` | Animate items in a list |

Respect users who prefer less motion with `@media (prefers-reduced-motion: reduce)`.

### Routing (Vue Router)

```bash
npm install vue-router
```

```js
// src/router/index.js
import { createRouter, createWebHistory } from "vue-router";
import HomeView from "../views/HomeView.vue";

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: "/", name: "home", component: HomeView },
    // lazy loaded: the code downloads only when the route is visited
    { path: "/users/:id", name: "user", component: () => import("../views/UserView.vue"), props: true },
    { path: "/:pathMatch(.*)*", name: "not-found", component: () => import("../views/NotFoundView.vue") },
  ],
});

export default router;
```

```js
// main.js
import router from "./router";
createApp(App).use(router).mount("#app");
```

```vue
<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink :to="{ name: 'user', params: { id: 42 } }">User 42</RouterLink>
  </nav>
  <RouterView />                          <!-- the matched page renders here -->
</template>
```

```vue
<script setup>
import { useRoute, useRouter } from "vue-router";

const route = useRoute();       // current route: route.params.id, route.query
const router = useRouter();     // navigation: router.push("/"), router.back()
</script>
```

| Tool | Purpose |
|---|---|
| `RouterLink` | Navigate without a full reload |
| `RouterView` | Where the matched component renders |
| `useRoute()` | Read the current route (params, query) |
| `useRouter()` | Navigate from code |
| Navigation guards | `router.beforeEach` can redirect before a page loads |
| Lazy routes | `() => import(...)` for code splitting |

Navigation guards run in the browser, so they improve the experience but **do not protect data**. Always enforce permissions on the server.

### State management (Pinia)

```bash
npm install pinia
```

```js
// main.js
import { createPinia } from "pinia";
createApp(App).use(createPinia()).mount("#app");
```

```js
// stores/counter.js: a "setup" store looks just like a composable
import { defineStore } from "pinia";
import { computed, ref } from "vue";

export const useCounterStore = defineStore("counter", () => {
  const count = ref(0);
  const double = computed(() => count.value * 2);
  function increment() {
    count.value++;
  }
  return { count, double, increment };
});
```

```vue
<script setup>
import { storeToRefs } from "pinia";
import { useCounterStore } from "./stores/counter";

const counter = useCounterStore();
const { count, double } = storeToRefs(counter);   // keeps reactivity when destructuring
const { increment } = counter;                    // actions can be destructured directly
</script>
```

| Need | Tool |
|---|---|
| Local state in one component | `ref` and `reactive` |
| Shared between a few components | Props and events, or provide and inject |
| Shared across the app | Pinia |
| Server data (caching, retries) | TanStack Query for Vue, or a framework's data tools |
| State that belongs in the URL | Vue Router query parameters |

### Data fetching

```vue
<script setup>
import { onMounted, ref } from "vue";

const users = ref([]);
const status = ref("loading");     // loading, success or error

onMounted(async () => {
  try {
    const response = await fetch("/api/users");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    users.value = await response.json();
    status.value = "success";
  } catch {
    status.value = "error";
  }
});
</script>

<template>
  <p v-if="status === 'loading'">Loading...</p>
  <p v-else-if="status === 'error'" role="alert">Something went wrong.</p>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

| Approach | Notes |
|---|---|
| `fetch` in `onMounted` or a watcher | Fine for learning: you handle errors and cancellation yourself |
| TanStack Query for Vue | Caching, retries and refetching built in |
| VueUse `useFetch` | A small reactive wrapper around `fetch` |
| Nuxt `useFetch` and `useAsyncData` | Server-aware data loading in Nuxt |

Always check `response.ok`, because `fetch` does not reject on a 404 or 500. Always show loading, error and empty states.

### Styling

| Option | Example |
|---|---|
| **Scoped styles** | `<style scoped>` limits CSS to the component |
| **Reaching into a child** | `:deep(.child-class)` inside a scoped style |
| **CSS Modules** | `<style module>` and `:class="$style.card"` |
| **State in CSS** | `color: v-bind(textColor);` inside `<style>` |
| **Global CSS** | Import a stylesheet in `main.js` |
| **Utility CSS** | Tailwind CSS works well with Vite and Vue |
| **Component libraries** | Vuetify, PrimeVue, Element Plus and others |

### TypeScript

```vue
<script setup lang="ts">
import { ref } from "vue";

interface Task {
  id: string;
  text: string;
  done: boolean;
}

// Type-based props and emits
const { items, max = 10 } = defineProps<{ items: Task[]; max?: number }>();
const emit = defineEmits<{ select: [id: string] }>();

const tasks = ref<Task[]>([]);
</script>
```

Use **`vue-tsc`** to type check `.vue` files (`npx vue-tsc --noEmit`), because plain `tsc` does not understand them.

### Options API versus Composition API

| | Composition API with `<script setup>` | Options API |
|---|---|---|
| **Style** | Functions and reactive variables | An object with `data`, `methods`, `computed` and so on |
| **Code reuse** | Composables | Mixins (not recommended) |
| **TypeScript** | Excellent | Good |
| **Learning curve** | Slightly more concepts | Easy to start |
| **Recommendation** | Recommended for new code | Fully supported, fine for small or existing projects |

Both work in Vue 3 and can be mixed in one project. This page uses the Composition API.

### Performance

| Technique | Use when |
|---|---|
| **`computed` for derived data** | Always: results are cached |
| **Stable `:key` values** | Always, for lists |
| **Lazy routes and `defineAsyncComponent`** | Large pages and rarely used features |
| **`shallowRef` and `shallowReactive`** | Large data structures where deep tracking is wasteful |
| **`v-once` and `v-memo`** | Static content or big lists with rare updates |
| **`<KeepAlive>`** | Avoid re-creating expensive components when switching |
| **Virtual scrolling** | Very long lists |
| **Avoid unnecessary watchers** | Prefer computed values |
| **Vue DevTools profiler** | Measure first, optimize second |
| **Vapor Mode (Vue 3.6)** | Smaller bundles and faster updates in performance-critical parts (opt-in) |

### Vapor Mode (Vue 3.6, opt-in)

Vapor Mode is a new compilation strategy for single-file components. It skips the virtual DOM and generates code that updates the DOM directly, with the goals of a smaller baseline bundle and better performance. You enable it per component:

```vue
<script setup vapor>
import { ref } from "vue";
const count = ref(0);
</script>

<template>
  <button @click="count++">{{ count }}</button>
</template>
```

| Fact | Detail |
|---|---|
| **Opt-in** | Normal components keep working, and you choose which ones use Vapor |
| **Subset of features** | Vapor supports most but not all existing Vue features: read the release notes for the current list |
| **Status** | Vue 3.6 was in its release-candidate phase at the time of writing: check whether it is stable |
| **Good first uses** | A performance-sensitive page in an existing app, or a small new app |

### Server rendering and Nuxt

| Need | Option |
|---|---|
| A client-side app only | Vue with Vite |
| SEO, fast first load, server rendering | **Nuxt** (the full-stack Vue framework) |
| A static site | Nuxt static generation, or VitePress for documentation sites |

Nuxt adds file-based routing, automatic imports, server rendering, API routes and data fetching helpers on top of Vue.

### Testing

| Tool | Use |
|---|---|
| **Vitest** | Fast unit test runner that works with Vite |
| **Vue Test Utils** | Mount components and interact with them in tests |
| **Playwright or Cypress** | End-to-end tests in a real browser |

Test what the user sees and does (clicking, typing, reading text), not internal details.

### Tooling overview

| Tool | Purpose |
|---|---|
| **create-vue** | Official project scaffolding |
| **Vite** | Dev server and bundler |
| **Vue (Official) extension for VS Code** | Syntax highlighting, type checking and IntelliSense for `.vue` files |
| **Vue DevTools** | Inspect components, Pinia stores, routes and performance |
| **ESLint with `eslint-plugin-vue`** | Finds mistakes and enforces conventions |
| **Prettier** | Automatic formatting |
| **vue-tsc** | Type checking for TypeScript projects |

---

<a id="checklist"></a>

## 3. Standard Checklist & Best Practices

### ✅ Core Features

- [ ] Single-file components and `<script setup>`
- [ ] Template interpolation and directives
- [ ] `ref`, `reactive` and `computed`
- [ ] Watchers (`watch` and `watchEffect`)
- [ ] Class and style bindings
- [ ] Conditional rendering (`v-if`, `v-show`)
- [ ] List rendering with `v-for` and `:key`
- [ ] Events and modifiers
- [ ] Forms and `v-model`
- [ ] Props, emits and `defineModel`
- [ ] Slots (default, named and scoped)
- [ ] Provide and inject
- [ ] Lifecycle hooks
- [ ] Template refs
- [ ] Composables
- [ ] Vue Router (routes, params, guards, lazy loading)
- [ ] Pinia stores
- [ ] Data fetching with loading and error states
- [ ] Transitions and animations
- [ ] Testing with Vitest and Vue Test Utils

### 🛠️ Setup Steps

- [ ] Install [Node.js](https://nodejs.org/) (a current LTS version: check vuejs.org for the minimum)
- [ ] Install a code editor such as [VS Code](https://code.visualstudio.com/)
- [ ] Install the **Vue (Official)** extension
- [ ] Create a project: `npm create vue@latest`
- [ ] Install dependencies and start the server: `npm install` then `npm run dev`
- [ ] Install the **Vue DevTools** browser extension
- [ ] Optional: add Vue Router, Pinia, Vitest, ESLint and Prettier when the project needs them

### 📋 Best Practices

**Components & Structure**
- [ ] Use `<script setup>` with the Composition API for new code
- [ ] Name component files in `PascalCase` (`UserCard.vue`), and use multi-word names to avoid clashing with HTML elements
- [ ] Keep components small and focused on one job
- [ ] Move reusable stateful logic into composables named `useSomething`
- [ ] Group files by feature as the project grows
- [ ] Declare props with types, and declare emits

**Reactivity & State**
- [ ] Prefer `ref` as the default, and use `reactive` for grouped state when it suits
- [ ] Use `computed` for derived values instead of storing duplicates
- [ ] Use watchers only for side effects
- [ ] Never change props inside the child: emit an event or use `defineModel`
- [ ] Do not destructure `reactive` objects without `toRefs`, and use `storeToRefs` for Pinia stores
- [ ] Keep state local, and use Pinia only for state that is truly shared
- [ ] Clean up timers, listeners and subscriptions in `onUnmounted`

**Templates**
- [ ] Always use a stable, unique `:key` with `v-for`
- [ ] Do not use `v-if` and `v-for` on the same element
- [ ] Keep template expressions simple: move logic into computed values or functions
- [ ] Use `v-show` for frequent toggles and `v-if` for rare ones
- [ ] Use `@submit.prevent` on forms

**Data & Routing**
- [ ] Always handle loading, error and empty states
- [ ] Check `response.ok` after `fetch`
- [ ] Lazy load route components and heavy components
- [ ] Use route params and query strings for state that should be shareable
- [ ] Use a data library (TanStack Query) for larger apps with server data

**Performance**
- [ ] Measure with Vue DevTools before optimizing
- [ ] Use `shallowRef` for large objects that are replaced, not mutated deeply
- [ ] Virtualize very long lists
- [ ] Avoid heavy work inside templates and computed values that re-run often
- [ ] Test performance on the production build (`npm run build` and `npm run preview`)

**Accessibility**
- [ ] Use semantic HTML: `button`, `nav`, `main`, `label`, and headings in order
- [ ] Never use a clickable `div` instead of a `button`
- [ ] Connect inputs to labels with `for` and `id` (use `useId()` for unique ids)
- [ ] Add meaningful `alt` text to images
- [ ] Manage focus when opening and closing dialogs and menus
- [ ] Announce dynamic changes with `aria-live`
- [ ] Make everything usable with the keyboard
- [ ] Use `eslint-plugin-vuejs-accessibility` to catch common issues

**Security**
- [ ] Vue escapes `{{ }}` interpolation automatically: keep using it for user content
- [ ] Avoid `v-html` with untrusted content, and sanitize the HTML if you must use it
- [ ] Never render user-provided strings as templates
- [ ] Validate user-controlled URLs before binding them to `href` or `src`, and block `javascript:` links
- [ ] Never put secrets in front-end code: `VITE_` environment variables are public in the built app
- [ ] Do not store tokens or sensitive data in `localStorage`
- [ ] Remember that route guards and client checks can be bypassed: always authorize on the server
- [ ] Run `npm audit` and keep dependencies updated
- [ ] Use HTTPS, and consider a Content Security Policy

**Quality & Testing**
- [ ] Add ESLint with `eslint-plugin-vue` and Prettier
- [ ] Test behavior with Vitest and Vue Test Utils
- [ ] Add a few end-to-end tests for key flows
- [ ] Use TypeScript and `vue-tsc` in larger projects
- [ ] Keep dependencies few, and check that each one is maintained

---

<a id="quickstart"></a>

## 4. Quick Start & Boilerplate Code

This starter is a small **task list** built with Vite. It demonstrates single-file components, props and events, `v-model`, `v-for` with keys, computed values, a composable, a watcher, `localStorage` and a light and dark theme.

### Step 1: Create the project

```bash
npm create vue@latest vue-starter
cd vue-starter
npm install
npm run dev
```

Answer **No** to the optional features for this starter. Delete any example components that were generated inside `src/components/`, then create or replace the files below.

### Folder layout

```
src/
├── main.js
├── App.vue
├── assets/
│   └── main.css
├── components/
│   ├── TaskForm.vue
│   └── TaskList.vue
└── composables/
    └── useLocalStorage.js
```

### `src/composables/useLocalStorage.js`

```js
import { ref, watch } from "vue";

// A composable: a ref that is saved in the browser
export function useLocalStorage(key, initialValue) {
  let saved = initialValue;

  try {
    const raw = localStorage.getItem(key);
    if (raw !== null) saved = JSON.parse(raw);
  } catch {
    // Bad data or unavailable storage: fall back to the initial value
  }

  const state = ref(saved);

  // deep: true also reacts to changes inside arrays and objects
  watch(
    state,
    (value) => {
      try {
        localStorage.setItem(key, JSON.stringify(value));
      } catch {
        // Storage can be full or unavailable: the app keeps working
      }
    },
    { deep: true }
  );

  return state;
}
```

### `src/components/TaskForm.vue`

```vue
<script setup>
import { ref } from "vue";

// The child tells the parent something happened by emitting an event
const emit = defineEmits(["add"]);

const text = ref("");

function submit() {
  const trimmed = text.value.trim();
  if (!trimmed) return;

  emit("add", trimmed);
  text.value = "";
}
</script>

<template>
  <!-- .prevent stops the page from reloading -->
  <form class="task-form" @submit.prevent="submit">
    <label for="task-input">New task</label>
    <input id="task-input" v-model="text" autocomplete="off" />
    <button type="submit">Add</button>
  </form>
</template>
```

### `src/components/TaskList.vue`

```vue
<script setup>
// Props flow down from the parent and are read-only
defineProps({
  tasks: { type: Array, required: true },
});

const emit = defineEmits(["toggle", "delete"]);
</script>

<template>
  <p v-if="tasks.length === 0">No tasks here.</p>

  <ul v-else class="task-list">
    <!-- :key is a stable, unique id from the data -->
    <li v-for="task in tasks" :key="task.id" :class="{ done: task.done }">
      <label>
        <input
          type="checkbox"
          :checked="task.done"
          @change="emit('toggle', task.id)"
        />
        <span>{{ task.text }}</span>
      </label>
      <button
        type="button"
        :aria-label="`Delete task: ${task.text}`"
        @click="emit('delete', task.id)"
      >
        Delete
      </button>
    </li>
  </ul>
</template>
```

### `src/App.vue`

```vue
<script setup>
import { computed, ref, watchEffect } from "vue";
import TaskForm from "./components/TaskForm.vue";
import TaskList from "./components/TaskList.vue";
import { useLocalStorage } from "./composables/useLocalStorage";

const FILTERS = ["all", "active", "done"];

// State: saved in the browser through the composable
const tasks = useLocalStorage("tasks", []);
const theme = useLocalStorage("theme", "light");
const filter = ref("all");

// Vue lets you change reactive state directly
function addTask(text) {
  tasks.value.push({ id: crypto.randomUUID(), text, done: false });
}

function toggleTask(id) {
  const task = tasks.value.find((item) => item.id === id);
  if (task) task.done = !task.done;
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

function toggleTheme() {
  theme.value = theme.value === "light" ? "dark" : "light";
}

// Computed values: derived from state, cached, never stored separately
const visibleTasks = computed(() =>
  tasks.value.filter((task) => {
    if (filter.value === "active") return !task.done;
    if (filter.value === "done") return task.done;
    return true;
  })
);

const remaining = computed(
  () => tasks.value.filter((task) => !task.done).length
);

// A watcher for a side effect: sync the theme with the page
watchEffect(() => {
  document.documentElement.dataset.theme = theme.value;
});
</script>

<template>
  <main class="app">
    <header>
      <h1>Task List</h1>
      <button type="button" @click="toggleTheme">Theme: {{ theme }}</button>
    </header>

    <!-- @add listens for the event emitted by the child -->
    <TaskForm @add="addTask" />

    <div class="filters" role="group" aria-label="Filter tasks">
      <button
        v-for="name in FILTERS"
        :key="name"
        type="button"
        :aria-pressed="filter === name"
        @click="filter = name"
      >
        {{ name }}
      </button>
    </div>

    <TaskList
      :tasks="visibleTasks"
      @toggle="toggleTask"
      @delete="deleteTask"
    />

    <!-- aria-live announces changes to screen readers -->
    <p aria-live="polite">{{ remaining }} task(s) left</p>
  </main>
</template>
```

### `src/main.js`

```js
import { createApp } from "vue";
import App from "./App.vue";
import "./assets/main.css";

createApp(App).mount("#app");
```

### `src/assets/main.css`

Replace the generated content with:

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

header,
.task-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-form {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  flex-wrap: wrap;
  margin: 1rem 0;
}

.task-form input {
  flex: 1;
  min-width: 160px;
}

.filters {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.filters button[aria-pressed="true"] {
  background: var(--primary);
  color: var(--bg);
}

.task-list {
  list-style: none;
  padding: 0;
}

.task-list li {
  padding: 0.5rem;
  background: var(--surface);
  border-radius: 8px;
  margin-bottom: 0.5rem;
}

.task-list li.done span {
  text-decoration: line-through;
  opacity: 0.6;
}

button:focus-visible,
input:focus-visible {
  outline: 3px solid var(--primary);
  outline-offset: 2px;
}
```

### Step 2: Build for production

```bash
npm run build       # creates the dist/ folder
npm run preview     # test the production build locally
```

**What this starter demonstrates:** single-file components with `<script setup>`, props and emitted events, `v-model` with a form, `v-for` with keys, `v-if` and `v-else` for the empty state, computed values for derived data, direct mutation of reactive state, a composable (`useLocalStorage`), a deep watcher and a `watchEffect`, class bindings, accessible labels, `aria-pressed` and `aria-live`, and a light and dark theme driven by CSS variables.

---

<a id="resources"></a>

## 5. Official Documentation & Resources

### 📚 Official Documentation

| Resource | Description | Link |
|---|---|---|
| Vue.js Documentation | The official guide and API reference | [![Vue Docs](https://img.shields.io/badge/Vue.js-Docs-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/) |
| Quick Start | Create your first project | [![Quick Start](https://img.shields.io/badge/Vue.js-Quick%20Start-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/guide/quick-start) |
| Vue on GitHub: releases | Release notes, including Vue 3.6 and Vapor Mode | [![Releases](https://img.shields.io/badge/GitHub-vuejs%2Fcore%20Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vuejs/core/releases) |
| create-vue | The official project scaffolding tool | [![create-vue](https://img.shields.io/badge/GitHub-create--vue-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vuejs/create-vue) |
| Nuxt | The full-stack framework built on Vue | [![Nuxt](https://img.shields.io/badge/Nuxt-Docs-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white)](https://nuxt.com/) |

### 🎓 Recommended Tutorials

| Resource | Description | Link |
|---|---|---|
| Vue Tutorial | The official interactive tutorial | [![Tutorial](https://img.shields.io/badge/Vue.js-Interactive%20Tutorial-3FB950?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/tutorial/) |
| Vue Style Guide | Official naming and structure conventions | [![Style Guide](https://img.shields.io/badge/Vue.js-Style%20Guide-F38020?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/style-guide/) |
| Vue API Reference | Every directive, component and function | [![API](https://img.shields.io/badge/Vue.js-API%20Reference-2F81F7?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/api/) |

### 🧰 Popular Libraries

| Resource | Description | Link |
|---|---|---|
| Vue Router | Official routing library | [![Vue Router](https://img.shields.io/badge/Vue%20Router-Docs-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://router.vuejs.org/) |
| Pinia | Official state management library | [![Pinia](https://img.shields.io/badge/Pinia-Docs-FFD859?style=for-the-badge&logoColor=black)](https://pinia.vuejs.org/) |
| Vue Test Utils | Mount and test components | [![Test Utils](https://img.shields.io/badge/Vue%20Test%20Utils-Docs-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://test-utils.vuejs.org/) |
| VueUse | A collection of ready-made composables | [![VueUse](https://img.shields.io/badge/VueUse-Docs-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vueuse.org/) |
| Vite | The build tool behind modern Vue projects | [![Vite](https://img.shields.io/badge/Vite-Docs-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/guide/) |

### 🎮 Practice Platforms

| Resource | Description | Link |
|---|---|---|
| Frontend Mentor | Real-world UI challenges you can build with Vue | [![Frontend Mentor](https://img.shields.io/badge/Frontend%20Mentor-Challenges-3F54A3?style=for-the-badge)](https://www.frontendmentor.io/challenges) |
| freeCodeCamp | Free front-end curriculum | [![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Practice-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/) |

### 🔗 Related Pages

<p align="center">
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Vue.js-Cheat%20Sheet-F38020?style=for-the-badge" alt="Vue.js Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Vue.js-Notes-3FB950?style=for-the-badge" alt="Vue.js Notes" /></a>
</p>