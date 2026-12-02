# ⚡ Vue.js Cheat Sheet

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A quick reference for Vue 3: single-file components, template syntax, reactivity, components, routing, state, testing and ready-to-copy patterns.

**Jump to:**
[Setup](#setup) · [SFC](#sfc) · [Template Syntax](#template) · [Directives](#directives) · [Reactivity](#reactivity) · [Watchers](#watchers) · [Class & Style](#bindings) · [Conditionals & Lists](#lists) · [Events](#events) · [Forms](#forms) · [Props & Emits](#props) · [Slots](#slots) · [Provide & Inject](#provide) · [Lifecycle](#lifecycle) · [Template Refs](#refs) · [Composables](#composables) · [Built-ins](#builtins) · [Vue Router](#router) · [Pinia](#pinia) · [Data Fetching](#fetching) · [Styling](#styling) · [TypeScript](#typescript) · [Options API](#options) · [Vapor Mode](#vapor) · [Testing](#testing) · [Snippets](#snippets) · [Warnings](#warnings) · [Mistakes](#mistakes)

---

<a id="setup"></a>

## 🧱 Setup & Commands

| Task | Command |
|---|---|
| Create a project | `npm create vue@latest` |
| Show all creation options | `npm create vue@latest -- --help` |
| Install dependencies | `npm install` |
| Start the dev server | `npm run dev` |
| Production build | `npm run build` |
| Preview the production build | `npm run preview` |
| Type check `.vue` files | `npx vue-tsc --noEmit` |
| Add Vue Router | `npm install vue-router` |
| Add Pinia | `npm install pinia` |
| Add testing tools | `npm install -D vitest @vue/test-utils jsdom` |
| Lint | `npx eslint .` |

```js
// src/main.js
import { createApp } from "vue";
import App from "./App.vue";

createApp(App).mount("#app");
```

| Use Vue without a build step | Code |
|---|---|
| CDN script | `<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>` |
| Then | `Vue.createApp({ data() { return { msg: "Hi" } } }).mount("#app")` |

**Requirements:** a current Node.js LTS (check vuejs.org for the minimum), and the **Vue (Official)** extension in VS Code.

---

<a id="sfc"></a>

## 📄 Single-File Component (SFC)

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
| `<script setup>` | Component logic: top-level variables, functions and imports are available in the template |
| `<template>` | The markup |
| `<style scoped>` | CSS limited to this component |

| Compiler macro | Purpose |
|---|---|
| `defineProps()` | Declare props |
| `defineEmits()` | Declare emitted events |
| `defineModel()` | Declare a `v-model` binding |
| `defineExpose()` | Choose what a parent can reach through a ref |
| `defineOptions()` | Set options such as `name` and `inheritAttrs` |
| `defineSlots()` | Type slots (TypeScript) |
| `withDefaults()` | Default values for type-based props |

Macros need no import. Name component files in `PascalCase` with multiple words, such as `UserCard.vue`.

---

<a id="template"></a>

## 🧩 Template Syntax

```vue
<template>
  <p>{{ message }}</p>                        <!-- text interpolation -->
  <p>{{ count * 2 }}</p>                      <!-- one JavaScript expression -->
  <p>{{ ok ? "Yes" : "No" }}</p>
  <a :href="url">Link</a>                     <!-- v-bind shorthand -->
  <img :src="imageUrl" :alt="imageAlt" />
  <div :id />                                 <!-- same-name shorthand: :id="id" (Vue 3.4+) -->
  <div v-bind="attrsObject"></div>            <!-- bind many attributes at once -->
  <div :[attrName]="value"></div>             <!-- dynamic argument -->
  <button @click="save">Save</button>         <!-- v-on shorthand -->
  <input v-model="name" />
  <p v-html="rawHtml"></p>                    <!-- raw HTML: only for trusted content -->
</template>
```

| Rule | Detail |
|---|---|
| Expressions only | One expression per binding: no `if`, no `for`, no assignments with statements |
| Refs unwrap | Top-level refs need no `.value` in templates |
| Interpolation is escaped | `{{ }}` is safe for user content |
| Boolean attributes | `:disabled="isBusy"` adds or removes the attribute |
| Fragments | A component can have several root elements |
| Comments | `<!-- comment -->` |

---

<a id="directives"></a>

## 🏷️ Directives

| Directive | Purpose | Example |
|---|---|---|
| `v-bind` or `:` | Bind an attribute or prop | `:class="cls"` |
| `v-on` or `@` | Listen to an event | `@click="go"` |
| `v-model` | Two-way binding | `v-model="text"` |
| `v-if` | Render when true | `v-if="show"` |
| `v-else-if` | Another condition | `v-else-if="loading"` |
| `v-else` | Fallback | `v-else` |
| `v-show` | Toggle `display` | `v-show="open"` |
| `v-for` | Render a list | `v-for="item in items" :key="item.id"` |
| `v-slot` or `#` | Slot content | `#header` |
| `v-html` | Raw HTML (dangerous with untrusted input) | `v-html="html"` |
| `v-text` | Set text content | `v-text="msg"` |
| `v-once` | Render once | `v-once` |
| `v-memo` | Skip updates unless values change | `v-memo="[id]"` |
| `v-pre` | Skip compilation | `v-pre` |
| `v-cloak` | Hide until compiled (CDN use) | `v-cloak` |

```vue
<script setup>
// A local custom directive: name it with a "v" prefix
const vFocus = { mounted: (el) => el.focus() };
</script>

<template>
  <input v-focus />
</template>
```

---

<a id="reactivity"></a>

## ⚡ Reactivity

```js
import { ref, reactive, computed, readonly } from "vue";

const count = ref(0);                    // any value
count.value++;                           // .value in script

const user = reactive({ name: "Ada", tags: [] });   // objects and arrays
user.name = "Grace";                     // no .value

const double = computed(() => count.value * 2);     // cached, derived value

const locked = readonly(user);           // a read-only view
```

| API | Purpose |
|---|---|
| `ref(x)` | Reactive value (use `.value` in script) |
| `reactive(obj)` | Reactive object or array |
| `computed(fn)` | Cached derived value |
| `readonly(x)` | Read-only proxy |
| `shallowRef(x)` | Only `.value` replacement is tracked (good for big objects) |
| `shallowReactive(obj)` | Only the top level is reactive |
| `triggerRef(ref)` | Force an update of a `shallowRef` |
| `toRef(obj, "key")` | A ref linked to one property |
| `toRefs(obj)` | An object of refs linked to every property |
| `toValue(x)` | Unwrap a ref or call a getter |
| `unref(x)` | Get `.value` if it is a ref |
| `isRef`, `isReactive`, `isReadonly` | Checks |
| `markRaw(obj)` | Never make this object reactive |
| `customRef(fn)` | A ref with your own tracking logic |
| `nextTick()` | Wait for the DOM to update |

```js
// Writable computed
const fullName = computed({
  get: () => `${first.value} ${last.value}`,
  set(value) {
    [first.value, last.value] = value.split(" ");
  },
});

// Destructuring a reactive object: keep reactivity with toRefs
const { name, tags } = toRefs(user);

// Wait for the DOM
count.value++;
await nextTick();     // the DOM now shows the new value
```

| Rule | Detail |
|---|---|
| `ref` is the safe default | Works for everything and can be replaced as a whole |
| `reactive` limits | Objects only, and replacing or destructuring it loses reactivity |
| Direct mutation is fine | `items.value.push(x)` and `user.name = "x"` trigger updates |
| Computed is cached | Re-runs only when a dependency changes |
| Computed must be pure | No side effects and no changing other state |
| Do not store derived data | Use `computed` instead of copying values |

---

<a id="watchers"></a>

## 👀 Watchers

```js
import { ref, watch, watchEffect, onWatcherCleanup } from "vue";

const query = ref("");

// watch one source
watch(query, async (newValue, oldValue) => {
  results.value = await search(newValue);
});

// watch several sources
watch([firstName, lastName], ([newFirst, newLast]) => { /* ... */ });

// watch a property: use a getter
watch(() => props.id, (id) => loadUser(id), { immediate: true });

// watch inside an object
watch(user, (value) => save(value), { deep: true });

// watchEffect: runs now and tracks whatever it reads
watchEffect(() => {
  document.title = `Results for ${query.value}`;
});
```

| Option | Meaning |
|---|---|
| `immediate: true` | Run the callback right away |
| `deep: true` | React to nested changes |
| `once: true` | Run the callback only once |
| `flush: "post"` | Run after the DOM has updated (default is before) |
| `flush: "sync"` | Run synchronously (use with care) |

```js
// Cancel stale work (Vue 3.5: onWatcherCleanup)
watch(id, (newId) => {
  const controller = new AbortController();
  fetch(`/api/items/${newId}`, { signal: controller.signal });
  onWatcherCleanup(() => controller.abort());   // call it synchronously inside the callback
});

// Stop, pause and resume (Vue 3.5)
const { stop, pause, resume } = watch(source, callback);
stop();
```

**Prefer `computed` over `watch`** when you only need a derived value. Use watchers for side effects such as requests, saving and logging.

---

<a id="bindings"></a>

## 🎨 Class & Style Bindings

```vue
<template>
  <div :class="{ active: isActive, 'text-danger': hasError }">Object</div>
  <div :class="[baseClass, isActive ? 'active' : '']">Array</div>
  <div class="card" :class="{ big: isBig }">Static and dynamic together</div>

  <div :style="{ color: textColor, fontSize: size + 'px' }">Inline style</div>
  <div :style="[baseStyles, overrideStyles]">Style array</div>
</template>
```

---

<a id="lists"></a>

## 🔀 Conditionals & Lists

```vue
<template>
  <p v-if="status === 'loading'">Loading...</p>
  <p v-else-if="status === 'error'" role="alert">Something went wrong.</p>
  <ul v-else>
    <li v-for="(todo, index) in todos" :key="todo.id">{{ index + 1 }}. {{ todo.text }}</li>
  </ul>

  <p v-show="isVisible">Toggled with CSS</p>

  <template v-if="user">
    <h2>{{ user.name }}</h2>
    <p>{{ user.bio }}</p>
  </template>

  <span v-for="n in 5" :key="n">{{ n }}</span>                         <!-- a number -->
  <p v-for="(value, key) in object" :key="key">{{ key }}: {{ value }}</p> <!-- an object -->
</template>
```

| Topic | Rule |
|---|---|
| `v-if` versus `v-show` | `v-if` adds or removes the element. `v-show` toggles `display`. Use `v-show` for frequent toggles |
| `:key` | Always use a stable, unique id with `v-for`, not the index when the list can change |
| `v-if` with `v-for` | Never on the same element: filter with a computed value |
| `<template v-for>` | Group several elements per item. Put the key on the `<template>` |

---

<a id="events"></a>

## 🖱️ Events

```vue
<template>
  <button @click="count++">Inline</button>
  <button @click="save">Method</button>
  <button @click="remove(item.id, $event)">With arguments</button>
  <form @submit.prevent="submit">...</form>
  <input @keyup.enter="send" />
</template>
```

| Modifier type | Modifiers |
|---|---|
| Event | `.stop`, `.prevent`, `.self`, `.capture`, `.once`, `.passive` |
| Keys | `.enter`, `.tab`, `.delete`, `.esc`, `.space`, `.up`, `.down`, `.left`, `.right` |
| System keys | `.ctrl`, `.alt`, `.shift`, `.meta`, `.exact` |
| Mouse buttons | `.left`, `.right`, `.middle` |

| Pattern | Code |
|---|---|
| Pass the handler | `@click="handler"` |
| Pass arguments | `@click="handler(arg)"` |
| Event object | `$event` in the template, or the first parameter of the handler |
| Chain modifiers | `@click.stop.prevent="go"` |
| Component event | `@select="onSelect"` (emitted with `emit("select", value)`) |

---

<a id="forms"></a>

## 📝 Forms

| Input | Usage |
|---|---|
| Text and textarea | `<input v-model="text" />` |
| Number | `<input v-model.number="age" type="number" />` |
| Checkbox (one) | `<input type="checkbox" v-model="agree" />` (a boolean) |
| Checkbox (many) | `<input type="checkbox" value="a" v-model="checked" />` (an array) |
| Radio | `<input type="radio" value="red" v-model="color" />` |
| Select | `<select v-model="choice"><option value="a">A</option></select>` |
| Multiple select | `<select multiple v-model="choices">` (an array) |
| Custom values | `<input type="checkbox" v-model="x" true-value="yes" false-value="no" />` |

| Modifier | Effect |
|---|---|
| `.trim` | Trim whitespace |
| `.number` | Convert to a number |
| `.lazy` | Update on `change` instead of `input` |

```vue
<script setup>
import { reactive } from "vue";

const form = reactive({ name: "", email: "", agree: false });

function submit() {
  console.log({ ...form });
}
</script>

<template>
  <form @submit.prevent="submit">
    <label for="name">Name</label>
    <input id="name" v-model.trim="form.name" required />

    <label for="email">Email</label>
    <input id="email" v-model="form.email" type="email" />

    <label><input v-model="form.agree" type="checkbox" /> I agree</label>

    <button type="submit">Sign up</button>
  </form>
</template>
```

---

<a id="props"></a>

## 📥 Props, Emits & `v-model`

### Props

```vue
<script setup>
// Runtime declaration
const props = defineProps({
  title: { type: String, required: true },
  size: { type: String, default: "md" },
  items: { type: Array, default: () => [] },       // objects and arrays need a factory function
  level: { type: Number, validator: (value) => value >= 1 && value <= 6 },
});

// Vue 3.5: destructuring props stays reactive, and supports defaults
const { title, size = "md" } = defineProps(["title", "size"]);
</script>
```

| Rule | Detail |
|---|---|
| Props flow down | Read-only: never change them in the child |
| Types | `String`, `Number`, `Boolean`, `Array`, `Object`, `Function`, `Date`, `Symbol` |
| Defaults | Use a factory function for objects and arrays |
| Pass non-strings with `:` | `:count="5"`, `:user="user"` |
| Boolean props | `<Modal open />` means `open` is true |
| Names | `camelCase` in script, `kebab-case` or `camelCase` in templates |

### Emits

```vue
<script setup>
const emit = defineEmits(["save", "cancel"]);

function onSave() {
  emit("save", { id: 1 });
}
</script>

<template>
  <button @click="onSave">Save</button>
</template>
```

```vue
<!-- Parent -->
<Editor @save="handleSave" @cancel="close" />
```

### `v-model` on a component

```vue
<!-- CustomInput.vue -->
<script setup>
const model = defineModel();               // the model value
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<CustomInput v-model="name" />
```

```vue
<!-- Several models: use names -->
<script setup>
const title = defineModel("title");
const open = defineModel("open", { default: false });
</script>

<!-- Usage -->
<Dialog v-model:title="heading" v-model:open="isOpen" />
```

---

<a id="slots"></a>

## 🕳️ Slots

```vue
<!-- Card.vue -->
<template>
  <section class="card">
    <header><slot name="header">Default title</slot></header>   <!-- named slot with fallback -->
    <slot />                                                    <!-- default slot -->
    <footer><slot name="footer" /></footer>
  </section>
</template>
```

```vue
<Card>
  <template #header><h2>Profile</h2></template>
  <p>Goes into the default slot.</p>
  <template #footer>Footer content</template>
</Card>
```

```vue
<!-- Scoped slot: the child shares data with the slot content -->
<!-- List.vue -->
<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <slot :item="item" :index="item.id">{{ item.name }}</slot>   <!-- fallback content -->
    </li>
  </ul>
</template>

<!-- Usage -->
<List :items="users">
  <template #default="{ item }"><strong>{{ item.name }}</strong></template>
</List>
```

| Tool | Purpose |
|---|---|
| `<slot />` | Default slot |
| `<slot name="x" />` | Named slot, used with `#x` |
| `<slot :prop="value" />` | Scoped slot: pass data to the parent |
| Fallback content | Put content between the slot tags |
| `#[dynamicName]` | Dynamic slot name |
| `$slots` and `useSlots()` | Check which slots were passed |

---

<a id="provide"></a>

## 🔗 Provide & Inject

```js
// In an ancestor
import { provide, ref, readonly } from "vue";

const theme = ref("light");
provide("theme", readonly(theme));                // share a read-only value
provide("setTheme", (value) => (theme.value = value));

// In any descendant
import { inject } from "vue";

const theme = inject("theme", "light");           // the second argument is the default
const setTheme = inject("setTheme");
```

```ts
// TypeScript: a typed key
import type { InjectionKey, Ref } from "vue";
export const ThemeKey: InjectionKey<Ref<string>> = Symbol("theme");
```

Use provide and inject for values needed deep in one subtree. For app-wide shared state, use **Pinia**.

---

<a id="lifecycle"></a>

## 🔄 Lifecycle Hooks

| Hook | When |
|---|---|
| `setup()` or `<script setup>` | Runs first (replaces `beforeCreate` and `created`) |
| `onBeforeMount` | Before mounting |
| `onMounted` | After mounting: DOM access and initial loading |
| `onBeforeUpdate` | Before a DOM update |
| `onUpdated` | After a DOM update |
| `onBeforeUnmount` | Before removal |
| `onUnmounted` | After removal: clean up timers and listeners |
| `onErrorCaptured` | When a descendant error is caught |
| `onActivated`, `onDeactivated` | A `<KeepAlive>` component is shown or hidden |

```js
import { onMounted, onUnmounted, ref } from "vue";

const width = ref(window.innerWidth);
const update = () => (width.value = window.innerWidth);

onMounted(() => window.addEventListener("resize", update));
onUnmounted(() => window.removeEventListener("resize", update));
```

Register hooks **synchronously** in `setup`, not inside async code after an `await`.

---

<a id="refs"></a>

## 🎯 Template Refs

```vue
<script setup>
import { onMounted, useTemplateRef } from "vue";

const input = useTemplateRef("search");        // Vue 3.5 and later

onMounted(() => input.value?.focus());
</script>

<template>
  <input ref="search" />
</template>
```

```vue
<!-- Before Vue 3.5: a ref with the same name as the ref attribute -->
<script setup>
import { ref, onMounted } from "vue";
const search = ref(null);
onMounted(() => search.value?.focus());
</script>
<template><input ref="search" /></template>
```

| Rule | Detail |
|---|---|
| Timing | The ref is `null` until the component is mounted |
| `v-for` | A ref used inside `v-for` becomes an array |
| Component refs | A parent only sees what the child exposes with `defineExpose({ focus })` |
| Use sparingly | Prefer props and events, and use refs for focus, scroll and measuring |

---

<a id="composables"></a>

## 🧰 Composables

A composable is a function named `useSomething` that packages **reusable stateful logic**.

```js
// composables/useToggle.js
import { ref } from "vue";

export function useToggle(initial = false) {
  const on = ref(initial);
  const toggle = () => (on.value = !on.value);
  return { on, toggle };
}
```

```vue
<script setup>
import { useToggle } from "./composables/useToggle";
const { on, toggle } = useToggle();
</script>
```

| Convention | Detail |
|---|---|
| Name | Start with `use` |
| Return | An object of refs and functions |
| Inputs | Accept refs or getters, and unwrap with `toValue()` |
| Where to call | Synchronously at the top of `<script setup>` |
| Clean up | Remove listeners and timers in `onUnmounted` |
| Ready-made | The **VueUse** library has many composables |

---

<a id="builtins"></a>

## 🧱 Built-in Components

### Transition

```vue
<Transition name="fade" mode="out-in">
  <p v-if="show">Hello</p>
</Transition>

<style>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

| Class | When |
|---|---|
| `fade-enter-from` | Start of entering |
| `fade-enter-active` | While entering |
| `fade-enter-to` | End of entering |
| `fade-leave-from` | Start of leaving |
| `fade-leave-active` | While leaving |
| `fade-leave-to` | End of leaving |

### Other built-ins

| Component | Purpose | Example |
|---|---|---|
| `<TransitionGroup>` | Animate list items (each needs a `:key`) | `<TransitionGroup name="list" tag="ul">` |
| `<KeepAlive>` | Keep a component's state when switching | `<KeepAlive include="Home,About">` |
| `<Teleport>` | Render content elsewhere in the DOM | `<Teleport to="body">...</Teleport>` |
| `<Suspense>` | Handle async dependencies (experimental) | Check the docs before using |
| `<component :is>` | Dynamic component | `<component :is="current" />` |

```vue
<!-- Async component: loaded only when needed -->
<script setup>
import { defineAsyncComponent } from "vue";
const HeavyChart = defineAsyncComponent(() => import("./HeavyChart.vue"));
</script>
```

---

<a id="router"></a>

## 🧭 Vue Router

```js
// src/router/index.js
import { createRouter, createWebHistory } from "vue-router";
import HomeView from "../views/HomeView.vue";

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: "/", name: "home", component: HomeView },
    { path: "/users/:id", name: "user", component: () => import("../views/UserView.vue"), props: true },
    {
      path: "/dashboard",
      component: () => import("../views/DashboardLayout.vue"),
      meta: { requiresAuth: true },
      children: [{ path: "settings", component: () => import("../views/SettingsView.vue") }],
    },
    { path: "/old", redirect: "/" },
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
  <RouterView />
</template>
```

```vue
<script setup>
import { useRoute, useRouter } from "vue-router";

const route = useRoute();            // route.params.id, route.query.q, route.path
const router = useRouter();

router.push("/");                                        // go to a path
router.push({ name: "user", params: { id: 1 } });        // by name
router.push({ path: "/search", query: { q: "vue" } });   // with a query string
router.replace("/login");                                // replace the history entry
router.back();                                           // go back
</script>
```

| Tool | Purpose |
|---|---|
| `RouterLink` | Navigate without a reload (gets `router-link-active` classes) |
| `RouterView` | Renders the matched component |
| `useRoute()` | Read the current route |
| `useRouter()` | Navigate from code |
| `createWebHistory()` | Clean URLs (the server must fall back to `index.html`) |
| `createWebHashHistory()` | URLs with `#`, works without server setup |
| `props: true` | Pass route params as component props |
| `meta` | Attach custom data to a route |
| `() => import(...)` | Lazy loading |

### Navigation guards

```js
router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !isLoggedIn()) {
    return { name: "login", query: { redirect: to.fullPath } };   // redirect
  }
  // return nothing, or true, to continue; return false to cancel
});
```

```vue
<script setup>
import { onBeforeRouteLeave } from "vue-router";

onBeforeRouteLeave(() => {
  if (hasUnsavedChanges.value) return window.confirm("Leave without saving?");
});
</script>
```

Guards run in the browser, so they improve the experience but **do not protect data**: always authorize on the server.

---

<a id="pinia"></a>

## 🍍 Pinia

```js
// main.js
import { createPinia } from "pinia";
createApp(App).use(createPinia()).mount("#app");
```

```js
// stores/counter.js: setup store (looks like a composable)
import { defineStore } from "pinia";
import { computed, ref } from "vue";

export const useCounterStore = defineStore("counter", () => {
  const count = ref(0);                              // state
  const double = computed(() => count.value * 2);    // getter
  function increment() { count.value++; }            // action
  return { count, double, increment };
});
```

```js
// Option store: the other style
export const useUserStore = defineStore("user", {
  state: () => ({ name: "Ada", loggedIn: false }),
  getters: { upper: (state) => state.name.toUpperCase() },
  actions: {
    login(name) {
      this.name = name;
      this.loggedIn = true;
    },
  },
});
```

```vue
<script setup>
import { storeToRefs } from "pinia";
import { useCounterStore } from "./stores/counter";

const counter = useCounterStore();
const { count, double } = storeToRefs(counter);    // keeps reactivity when destructuring state and getters
const { increment } = counter;                     // actions can be destructured directly
</script>
```

| Task | Code |
|---|---|
| Change several values at once | `store.$patch({ count: 5 })` |
| Reset (option stores) | `store.$reset()` |
| React to any change | `store.$subscribe((mutation, state) => { ... })` |
| Call an action | `store.increment()` |

| Rule | Detail |
|---|---|
| Destructure with `storeToRefs` | Plain destructuring of state loses reactivity |
| Keep stores focused | One store per feature |
| Server data | Use a data library such as TanStack Query for caching and refetching |

---

<a id="fetching"></a>

## 🌍 Data Fetching

```vue
<script setup>
import { onMounted, ref } from "vue";

const users = ref([]);
const status = ref("loading");       // loading, success or error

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

```js
// TanStack Query for Vue (install @tanstack/vue-query and add VueQueryPlugin with app.use)
import { useQuery } from "@tanstack/vue-query";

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

<a id="styling"></a>

## 🎨 Styling

| Feature | Example |
|---|---|
| Scoped styles | `<style scoped>` |
| Style a child component's inner element | `:deep(.child-class) { ... }` |
| Style slot content | `:slotted(.item) { ... }` |
| Global rule inside scoped style | `:global(body) { ... }` |
| CSS Modules | `<style module>` then `:class="$style.card"` |
| State in CSS | `color: v-bind(textColor);` |
| Global stylesheet | `import "./assets/main.css";` in `main.js` |
| Utility CSS | Tailwind CSS with the Vite plugin |

```vue
<script setup>
import { ref } from "vue";
const textColor = ref("tomato");
</script>

<style scoped>
.title {
  color: v-bind(textColor);      /* reactive: updates when textColor changes */
}
</style>
```

---

<a id="typescript"></a>

## 🟦 TypeScript

```vue
<script setup lang="ts">
import { computed, ref, useTemplateRef } from "vue";

interface Task {
  id: string;
  text: string;
  done: boolean;
}

// Type-based props and emits
const { items, max = 10 } = defineProps<{ items: Task[]; max?: number }>();
const emit = defineEmits<{ select: [id: string]; close: [] }>();

// Typed state
const tasks = ref<Task[]>([]);
const count = computed<number>(() => tasks.value.length);

// Typed template ref
const input = useTemplateRef<HTMLInputElement>("input");

// Typed event handler
function onInput(event: Event) {
  const target = event.target as HTMLInputElement;
  console.log(target.value);
}
</script>
```

| Task | Code |
|---|---|
| Default values for type-based props | `withDefaults(defineProps<Props>(), { size: "md" })` or destructure with defaults (Vue 3.5) |
| Typed model | `const model = defineModel<string>()` |
| Typed slots | `defineSlots<{ default(props: { item: Task }): any }>()` |
| Type a component instance | `InstanceType<typeof MyComponent>` |
| Type check `.vue` files | `npx vue-tsc --noEmit` |

---

<a id="options"></a>

## 🏛️ Options API (for reading older code)

```vue
<script>
export default {
  props: { start: { type: Number, default: 0 } },
  data() {
    return { count: this.start };
  },
  computed: {
    double() { return this.count * 2; },
  },
  watch: {
    count(newValue) { console.log(newValue); },
  },
  methods: {
    increment() { this.count++; },
  },
  mounted() {
    console.log("mounted");
  },
};
</script>
```

| Options API | Composition API equivalent |
|---|---|
| `data()` | `ref` and `reactive` |
| `computed` | `computed()` |
| `methods` | Plain functions |
| `watch` | `watch()` and `watchEffect()` |
| `mounted` and others | `onMounted` and others |
| `this.$refs` | `useTemplateRef()` |
| Mixins | Composables |

---

<a id="vapor"></a>

## 🌫️ Vapor Mode (Vue 3.6, opt-in)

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
| What it is | A compilation mode that skips the virtual DOM and updates the DOM directly |
| Opt-in | Add `vapor` to `<script setup>` for chosen components only |
| Subset of features | Most but not all Vue features are supported: check the release notes |
| Status | Vue 3.6 was in its release-candidate phase at the time of writing: check whether it is stable |
| Good first uses | A performance-sensitive page, or a small new app |

---

<a id="testing"></a>

## 🧪 Testing (Vitest + Vue Test Utils)

```js
// vite.config.js
import { defineConfig } from "vitest/config";
import vue from "@vitejs/plugin-vue";

export default defineConfig({
  plugins: [vue()],
  test: { environment: "jsdom" },
});
```

```js
// Counter.test.js
import { mount } from "@vue/test-utils";
import { describe, it, expect } from "vitest";
import Counter from "./Counter.vue";

describe("Counter", () => {
  it("increments when the button is clicked", async () => {
    const wrapper = mount(Counter);

    await wrapper.find("button").trigger("click");

    expect(wrapper.text()).toContain("1");
  });

  it("renders a prop", () => {
    const wrapper = mount(Counter, { props: { start: 5 } });
    expect(wrapper.text()).toContain("5");
  });
});
```

| Tool | Use |
|---|---|
| `mount(Component, options)` | Render a component fully |
| `wrapper.find(selector)` | Find an element |
| `trigger("click")` | Simulate an event (await it) |
| `setValue("text")` | Fill an input |
| `wrapper.emitted()` | Check emitted events |
| `props`, `global.plugins` | Pass props, or install a router or Pinia for the test |
| Playwright or Cypress | End-to-end tests in a real browser |

**Principle:** test what the user sees and does, not the component's internals.

---

<a id="snippets"></a>

## 🧪 Ready-to-Copy Snippets

### Debounced value

```js
// composables/useDebounce.js
import { ref, watch } from "vue";

export function useDebounce(source, delay = 300) {
  const debounced = ref(source.value);
  let timer;

  watch(source, (value) => {
    clearTimeout(timer);
    timer = setTimeout(() => (debounced.value = value), delay);
  });

  return debounced;
}
```

### Fetch composable with cancellation

```js
// composables/useFetch.js
import { ref, toValue, watchEffect } from "vue";

export function useFetch(url) {
  const data = ref(null);
  const error = ref(null);
  const loading = ref(false);

  watchEffect((onCleanup) => {
    const controller = new AbortController();
    onCleanup(() => controller.abort());          // cancel the old request when the url changes

    loading.value = true;
    error.value = null;

    fetch(toValue(url), { signal: controller.signal })
      .then((response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json();
      })
      .then((json) => { data.value = json; })
      .catch((err) => { if (err.name !== "AbortError") error.value = err; })
      .finally(() => { if (!controller.signal.aborted) loading.value = false; });
  });

  return { data, error, loading };
}
```

### Modal with Teleport and the Escape key

```vue
<script setup>
import { onMounted, onUnmounted } from "vue";

const open = defineModel("open", { default: false });

function onKey(event) {
  if (event.key === "Escape") open.value = false;
}

onMounted(() => window.addEventListener("keydown", onKey));
onUnmounted(() => window.removeEventListener("keydown", onKey));
</script>

<template>
  <Teleport to="body">
    <div v-if="open" class="backdrop" @click.self="open = false">
      <div role="dialog" aria-modal="true" class="modal">
        <slot />
        <button type="button" @click="open = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

### Click outside (custom directive)

```vue
<script setup>
const vClickOutside = {
  mounted(el, binding) {
    el._handler = (event) => {
      if (!el.contains(event.target)) binding.value(event);
    };
    document.addEventListener("click", el._handler);
  },
  unmounted(el) {
    document.removeEventListener("click", el._handler);
  },
};
</script>

<template>
  <div v-click-outside="closeMenu">...</div>
</template>
```

### Dark mode, saved and synced

```js
// composables/useTheme.js
import { ref, watchEffect } from "vue";

export function useTheme() {
  const theme = ref(localStorage.getItem("theme") ?? "light");

  watchEffect(() => {
    document.documentElement.dataset.theme = theme.value;
    localStorage.setItem("theme", theme.value);
  });

  const toggle = () => (theme.value = theme.value === "light" ? "dark" : "light");
  return { theme, toggle };
}
```

### Custom input with `defineModel`

```vue
<!-- TextField.vue -->
<script setup>
import { useId } from "vue";

defineProps({ label: String });
const model = defineModel();
const id = useId();                          // unique id for the label (Vue 3.5)
</script>

<template>
  <label :for="id">{{ label }}</label>
  <input :id="id" v-model="model" />
</template>
```

### Search that filters a list

```vue
<script setup>
import { computed, ref } from "vue";

const props = defineProps({ items: { type: Array, required: true } });
const query = ref("");

const results = computed(() =>
  props.items.filter((item) => item.toLowerCase().includes(query.value.toLowerCase()))
);
</script>

<template>
  <label for="q">Search</label>
  <input id="q" v-model="query" />
  <ul>
    <li v-for="item in results" :key="item">{{ item }}</li>
  </ul>
  <p v-if="results.length === 0">Nothing found.</p>
</template>
```

### Loading, error and empty states

```vue
<template>
  <p v-if="loading">Loading...</p>
  <p v-else-if="error" role="alert">Could not load data.</p>
  <p v-else-if="items.length === 0">Nothing found.</p>
  <ul v-else>
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

### Protected route

```js
router.beforeEach((to) => {
  const auth = useAuthStore();                    // a Pinia store
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: "login", query: { redirect: to.fullPath } };
  }
});
```

### Lazy load a heavy component

```vue
<script setup>
import { defineAsyncComponent } from "vue";

const Chart = defineAsyncComponent(() => import("./Chart.vue"));
</script>

<template>
  <Chart v-if="showChart" />
</template>
```

---

<a id="warnings"></a>

## 🐞 Common Warnings & Errors

*Messages are paraphrased: search for the key words in the docs.*

| Message or symptom | Usual cause and fix |
|---|---|
| Property was accessed during render but is not defined | A typo, or the value is not returned or declared in `<script setup>` |
| Failed to resolve component | The component is not imported, or the name is misspelled |
| Invalid prop: type check failed | The wrong type was passed: use `:` for numbers, booleans and objects |
| Set operation on key failed: target is readonly | You changed a prop: emit an event, or use `defineModel` |
| Duplicate keys found during update | Two `v-for` items share a key: use unique ids |
| Extraneous non-props attributes | A component with several roots received attributes: bind `$attrs` or use one root |
| Hydration mismatch | Server and client HTML differ: avoid random and time-based values in render, and check invalid HTML nesting |
| Cannot read properties of null (a template ref) | The ref is used before mounting: use it in `onMounted` |
| A ref shows as an object in the console | You forgot `.value` in script |
| Reactivity lost after destructuring | Use `toRefs`, `toRef` or `storeToRefs`, or destructure props with Vue 3.5 |
| Maximum recursive updates exceeded | A watcher or computed value changes its own dependency: break the loop |
| Component is missing template or render function | A file without a template, or a wrong import path |
| Router warns: no match found for location | The route does not exist: add a catch-all route |
| A page works in dev but 404s on refresh in production | With `createWebHistory`, configure the server to fall back to `index.html` |
| Style does not apply to a child element | Scoped styles stop at the child root: use `:deep()` |
| Hot reload does not update | Check the console for errors, and restart the dev server |

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Forgetting `.value` in script | Refs need `.value` in script, but not in templates |
| Destructuring a `reactive` object | Use `toRefs`, or use `ref` instead |
| Replacing a `reactive` object (`state = {...}`) | Change its properties, or use a `ref` |
| Changing a prop in the child | Emit an event, or use `defineModel` |
| Using `v-for` without `:key` | Add a stable, unique `:key` |
| `v-if` and `v-for` on one element | Filter with a computed value |
| Using the array index as a key for changing lists | Use a stable id |
| Putting logic in the template | Move it into `computed` or functions |
| Using `watch` where `computed` fits | Use `computed` for derived values |
| Using methods for derived data in templates | Methods re-run every render: use `computed` |
| Mutating a computed value | Computed values are read-only unless you define a setter |
| Calling a composable inside an event or after `await` | Call composables synchronously at the top of `setup` |
| Forgetting to clean up listeners and timers | Clean up in `onUnmounted` |
| Passing a number as `count="5"` | Use `:count="5"` |
| Using `v-html` with user content | Avoid it, or sanitize the HTML |
| Binding user URLs to `href` without checks | Validate the protocol and block `javascript:` |
| Relying on route guards for security | Authorize on the server too |
| Secrets in `VITE_` variables | Anything in front-end code is public |
| Using Vue 2 patterns (`Vue.set`, filters, `$on`) | They were removed in Vue 3 |
| Mixing too much global state | Keep state local, and use Pinia for what is truly shared |
| Not handling loading and error states | Always render loading, error and empty states |
| Skipping `response.ok` | `fetch` does not reject on 404 or 500 |
| Creating new projects with Vue CLI or Vue 2 | Use `npm create vue@latest` |

---

## 💡 Quick Reminders

- Use `<script setup>` with the Composition API for new code
- `.value` in script, no `.value` in templates
- `ref` is the safe default, `computed` for derived data, `watch` for side effects
- Props flow down and events flow up: never change a prop in the child
- Always use a stable, unique `:key` with `v-for`
- Never put `v-if` and `v-for` on the same element
- Call composables at the top of `<script setup>`, and clean up in `onUnmounted`
- Use `storeToRefs` when destructuring Pinia state
- Handle loading, error and empty states, and check `response.ok`
- Avoid `v-html` with untrusted content
- Never put secrets in front-end code
- Check the release notes for Vue 3.6 and Vapor Mode before using them