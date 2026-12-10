# 🌬️ Tailwind CSS Documentation

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A complete guide to Tailwind CSS: what it is, how utility classes work, responsive design, dark mode, customization with `@theme`, best practices and a ready-to-use starter project.

## 📑 Contents

| # | Section | What's inside |
|---|---|---|
| 1 | [Executive Summary & Use Cases](#summary) | What Tailwind CSS is and when to use it |
| 2 | [Core Concepts & Architecture](#concepts) | Utility classes, variants, responsive design, dark mode, theme, custom CSS, v4 changes |
| 3 | [Standard Checklist & Best Practices](#checklist) | Features, setup steps, performance, accessibility and security tips |
| 4 | [Quick Start & Boilerplate Code](#quickstart) | A small, commented starter project with Vite |
| 5 | [Official Documentation & Resources](#resources) | Verified docs, tutorials and practice platforms |

---

<a id="summary"></a>

## 1. Executive Summary & Use Cases

**Tailwind CSS** is a free, open-source, **utility-first** CSS framework. Instead of writing your own CSS classes like `.card` or `.btn`, you build designs by combining small, single-purpose classes directly in your HTML or JSX: `flex`, `p-4`, `text-center`, `bg-blue-500`, `rounded-lg`.

```html
<!-- Traditional CSS: write the class, then write the CSS in another file -->
<button class="btn">Save</button>

<!-- Tailwind: style it right where you use it -->
<button class="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-700">
  Save
</button>
```

Tailwind scans your files, finds the classes you actually use, and generates **only that CSS**. There is no large stylesheet to maintain, and the final CSS file stays small.

**Primary purpose:** build custom, consistent, responsive interfaces quickly, without leaving your markup and without fighting with naming and specificity.

| Idea | Meaning |
|---|---|
| **Utility-first** | Each class does one small job, and you combine them |
| **Design tokens** | Spacing, colors and sizes come from a shared scale, which keeps the design consistent |
| **State variants** | Prefixes such as `hover:`, `focus:`, `md:` and `dark:` apply a utility only in that situation |
| **Generated on demand** | Only the classes you use end up in the CSS |
| **No component styles included** | Tailwind gives you building blocks, not ready-made buttons or cards |

### Tailwind compared with other approaches

| | Plain CSS or BEM | Bootstrap | Tailwind CSS |
|---|---|---|---|
| **Approach** | You write all CSS and class names | Ready-made components | Small utility classes |
| **Ready-made components** | No | Yes (navbar, modal, card) | No (use a component library if you want them) |
| **Look of the result** | Fully custom | Recognizable default look | Fully custom |
| **Naming classes** | You invent every name | Class names are given | Almost no naming |
| **Responsive and states** | Write media queries and selectors yourself | Built-in grid and classes | Prefixes on any utility |
| **CSS file size** | Grows with the project | A large file | Stays small |
| **Learning curve** | CSS knowledge is enough | Learn the components | Learn the class names (needs CSS knowledge) |

### When to use it

| Use it when | Example |
|---|---|
| You want a custom design, quickly | Landing pages, dashboards, SaaS products |
| You work with components | React, Vue, Next.js, Svelte and others |
| A team needs a consistent design system | Shared spacing, colors and typography |
| You want to avoid writing and maintaining lots of CSS | Prototypes and long-term products |
| You want responsive design with little effort | Mobile-first layouts |

### When something else may be better

| Situation | Consider |
|---|---|
| You want ready-made components with no design work | Bootstrap, or a Tailwind component library (daisyUI, shadcn/ui) |
| A tiny project with only a few styles | Plain CSS |
| You must support very old browsers | Tailwind v3.4 (v4 needs modern browsers) |

> **Note on versions:** this page targets **Tailwind CSS v4**. It needs modern browsers (the docs list Safari 16.4+, Chrome 111+ and Firefox 128+), so check the [compatibility page](https://tailwindcss.com/docs/compatibility). Many tutorials online still show **v3** setups with `tailwind.config.js` and `@tailwind base;`, and those differ from v4 (see "What changed in v4" below).

---

<a id="concepts"></a>

## 2. Core Concepts & Architecture

### How Tailwind works

1. You write class names in your HTML, JSX or template files
2. Tailwind **scans your source files automatically** for anything that looks like a class name
3. It generates **only the CSS** for the classes it found
4. Your build tool (Vite or PostCSS) includes that CSS in your page
5. In development it rebuilds almost instantly when you save

```
your files (HTML, JSX, Vue...)  →  Tailwind scans class names  →  generates only the used CSS  →  small CSS file
```

Tailwind v4 uses a faster engine, detects your source files automatically, and is configured **in CSS** instead of a JavaScript file.

### Installation options

| Method | Best for |
|---|---|
| **Vite plugin** (`@tailwindcss/vite`) | Vite projects: React, Vue, Svelte and plain Vite (**recommended**) |
| **PostCSS plugin** (`@tailwindcss/postcss`) | Next.js and other PostCSS-based setups |
| **CLI** (`@tailwindcss/cli`) | Projects with no bundler |
| **Play CDN** | Quick experiments only, **not for production** |
| **Framework guides** | Next.js, Nuxt, Laravel, SvelteKit and others each have an official guide |

```bash
npm install tailwindcss @tailwindcss/vite
```

```js
// vite.config.js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

```css
/* src/style.css */
@import "tailwindcss";
```

```html
<link href="/src/style.css" rel="stylesheet" />
<!-- or import "./style.css" in your main JavaScript file -->
```

Projects created with `create-next-app` offer Tailwind during setup, so Next.js needs no manual install.

### Preflight (the base reset)

Tailwind includes a small reset called **Preflight**. It removes the browser's default styling so you start from a clean slate:

| Reset | Result |
|---|---|
| Headings and paragraphs | No default size or margins |
| Lists | No bullets or numbers (add `list-disc` and `list-inside` back when needed) |
| Borders | `box-sizing: border-box` on everything |
| Images and media | Displayed as blocks, never wider than their container |
| Buttons and forms | Reset to a neutral look |

This is why a plain `<h1>` looks like normal text until you add `text-3xl font-bold`.

### Utility classes

Each class sets one or a few CSS properties.

| Group | Example classes | What they do |
|---|---|---|
| **Layout** | `block`, `inline-block`, `hidden`, `container`, `relative`, `absolute` | Display and positioning |
| **Flexbox** | `flex`, `flex-col`, `items-center`, `justify-between`, `gap-4`, `flex-1` | Flex layouts |
| **Grid** | `grid`, `grid-cols-3`, `col-span-2`, `gap-6` | Grid layouts |
| **Spacing** | `p-4`, `px-6`, `py-2`, `m-4`, `mx-auto`, `mt-8`, `space-y-4` | Padding and margin |
| **Sizing** | `w-full`, `w-1/2`, `h-screen`, `size-10`, `max-w-md`, `min-h-screen` | Width and height |
| **Typography** | `text-lg`, `font-bold`, `leading-6`, `tracking-wide`, `text-center`, `uppercase` | Text styling |
| **Colors** | `text-gray-700`, `bg-blue-500`, `border-red-300`, `bg-black/50` | Color, with optional opacity |
| **Borders** | `border`, `border-2`, `rounded-lg`, `rounded-full`, `divide-y` | Borders and corners |
| **Effects** | `shadow-md`, `opacity-50`, `blur-sm`, `ring-2` | Shadows and visual effects |
| **Transitions** | `transition`, `duration-200`, `ease-out`, `hover:scale-105` | Smooth changes |
| **Animation** | `animate-spin`, `animate-pulse`, `animate-bounce` | Built-in animations |
| **Interactivity** | `cursor-pointer`, `select-none`, `pointer-events-none` | Mouse and selection behavior |
| **Accessibility** | `sr-only`, `not-sr-only` | Content for screen readers only |

### The spacing scale

Spacing utilities use a **shared scale**. In Tailwind v4 the base unit is `0.25rem` (4px), and the number you write is a multiplier.

| Class | Value | Pixels (at 16px root) |
|---|---|---|
| `p-1` | `0.25rem` | 4px |
| `p-2` | `0.5rem` | 8px |
| `p-4` | `1rem` | 16px |
| `p-8` | `2rem` | 32px |
| `p-16` | `4rem` | 64px |

In v4, any number works: `w-17`, `mt-13` and `p-2.5` are generated from the same scale. The same scale is used for margin, padding, gap, width, height and more, which keeps designs consistent.

### State variants

A **variant** is a prefix that applies a utility only in a given situation.

```html
<button class="bg-blue-600 text-white hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-blue-600 active:scale-95 disabled:opacity-50">
  Save
</button>
```

| Variant | When it applies |
|---|---|
| `hover:` | The pointer is over the element (only on devices that support hover) |
| `focus:`, `focus-visible:` | The element has focus, or keyboard focus |
| `active:` | The element is being pressed |
| `disabled:` | A disabled form control |
| `first:`, `last:`, `odd:`, `even:` | Position among siblings |
| `placeholder:` | Placeholder text |
| `file:` | The button part of a file input |
| `group-hover:` | A parent marked with `group` is hovered |
| `peer-checked:` | A previous sibling marked with `peer` is checked |
| `has-[...]:` | The element contains something matching a selector |
| `aria-checked:`, `aria-expanded:` | ARIA attribute states |
| `data-[state=open]:` | Custom `data-` attribute values |
| `not-*:` | The opposite of a variant |
| `motion-reduce:`, `motion-safe:` | The user's reduced-motion setting |
| `print:` | Printing |
| `starting:` | The starting style of an element as it appears |

```html
<!-- group: style children when the parent is hovered -->
<a href="#" class="group block rounded-lg p-4 hover:bg-slate-100">
  <h3 class="font-semibold group-hover:text-blue-600">Title</h3>
  <p class="text-sm text-slate-500">Description</p>
</a>

<!-- peer: style an element based on a sibling's state -->
<input type="checkbox" id="agree" class="peer" />
<label for="agree" class="text-slate-500 peer-checked:text-green-600">I agree</label>
```

**Stacking variants:** combine as many as you need, in the order you read them, from left to right: `dark:md:hover:bg-blue-500`.

### Responsive design

Tailwind is **mobile-first**: an unprefixed utility applies to **all** screen sizes, and a prefixed one applies from that size **and up**.

| Prefix | Minimum width | CSS |
|---|---|---|
| (none) | 0 | Applies to every size |
| `sm:` | 40rem (640px) | `@media (width >= 40rem)` |
| `md:` | 48rem (768px) | `@media (width >= 48rem)` |
| `lg:` | 64rem (1024px) | `@media (width >= 64rem)` |
| `xl:` | 80rem (1280px) | `@media (width >= 80rem)` |
| `2xl:` | 96rem (1536px) | `@media (width >= 96rem)` |

```html
<!-- One column on phones, two on tablets, three on laptops -->
<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">...</div>

<!-- Stacked on small screens, side by side on medium screens -->
<div class="flex flex-col gap-4 md:flex-row">...</div>

<!-- Hidden on phones, visible from md up -->
<nav class="hidden md:flex">...</nav>
```

| Tip | Detail |
|---|---|
| **Think small first** | Write the mobile layout without prefixes, then add `md:` and `lg:` for larger screens |
| **`sm:` is not "mobile"** | It means "640px and up": use no prefix for mobile |
| **`max-md:`** | Applies below the `md` breakpoint |
| **Ranges** | `md:max-lg:flex` applies only between those two sizes |
| **Container queries** | Mark a parent with `@container`, then use `@sm:` and `@lg:` variants on children to respond to the parent's width |

### Dark mode

By default, the `dark:` variant follows the user's system setting (`prefers-color-scheme`).

```html
<div class="bg-white text-slate-900 dark:bg-slate-900 dark:text-white">...</div>
```

To switch dark mode with a button (or a saved choice), tell Tailwind to use a class on a parent element:

```css
@import "tailwindcss";

/* Dark mode applies when an ancestor has the "dark" class */
@custom-variant dark (&:where(.dark, .dark *));
```

```js
// Toggle the class on the <html> element
document.documentElement.classList.toggle("dark");
```

You can use a data attribute instead: `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));`.

### Arbitrary values and variants

When the scale does not have what you need, use square brackets.

| Syntax | Example | Meaning |
|---|---|---|
| Arbitrary value | `w-[320px]`, `bg-[#316ff6]`, `top-[117px]` | A one-off value |
| Underscores for spaces | `grid-cols-[1fr_2fr]` | `grid-template-columns: 1fr 2fr` |
| Arbitrary property | `[mask-type:luminance]` | Any CSS property |
| CSS variable shorthand | `bg-(--brand-color)` | `background-color: var(--brand-color)` |
| Arbitrary variant | `[&>p]:mt-4`, `[&:nth-child(3)]:underline` | A custom selector |
| Opacity modifier | `bg-black/50`, `text-blue-600/75` | Color with transparency |
| Important | `bg-red-500!` | Adds `!important` (the `!` goes at the end in v4) |

Use arbitrary values sparingly. If you repeat one, add it to your theme.

### Customizing the theme with `@theme`

In v4, you customize Tailwind **inside your CSS file** with the `@theme` directive. Each theme variable creates the matching utilities.

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.19 260);     /* creates bg-brand-500, text-brand-500, border-brand-500 */
  --color-brand-600: oklch(0.55 0.2 260);
  --font-display: "Poppins", sans-serif;       /* creates font-display */
  --breakpoint-3xl: 120rem;                    /* creates the 3xl: variant */
  --radius-card: 1rem;                         /* creates rounded-card */
}
```

| Theme namespace | Creates utilities for |
|---|---|
| `--color-*` | `bg-*`, `text-*`, `border-*`, `fill-*` and more |
| `--font-*` | `font-*` (font families) |
| `--text-*` | `text-*` (font sizes) |
| `--font-weight-*` | `font-*` (weights) |
| `--tracking-*`, `--leading-*` | Letter spacing and line height |
| `--spacing-*` and `--spacing` | Spacing, sizing and gaps |
| `--breakpoint-*` | Responsive variants |
| `--container-*` | Container query sizes and `max-w-*` |
| `--radius-*` | `rounded-*` |
| `--shadow-*` | `shadow-*` |
| `--animate-*` | `animate-*` |
| `--ease-*` | `ease-*` |

```css
/* Reset a whole namespace and define your own palette */
@theme {
  --color-*: initial;
  --color-white: #ffffff;
  --color-midnight: #121063;
  --color-tahiti: #3ab7bf;
}

/* Add a custom animation */
@theme {
  --animate-fade-in: fade-in 0.3s ease-out;

  @keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
  }
}
```

All theme variables are also available as real **CSS variables** at runtime, for example `var(--color-brand-500)`.

### Adding your own CSS

| Directive | Purpose | Example |
|---|---|---|
| `@layer components` | Add reusable component classes, which utilities can still override | `@layer components { .btn { ... } }` |
| `@apply` | Use utility classes inside your own CSS | `@apply rounded-lg px-4 py-2;` |
| `@utility` | Create a custom utility that works with variants | `@utility tab-4 { tab-size: 4; }` |
| `@custom-variant` | Create a custom variant | `@custom-variant theme-midnight (&:where([data-theme="midnight"] *));` |
| `@variant` | Apply a variant to your own CSS | `@variant dark { background: black; }` |
| `@source` | Tell Tailwind to scan an extra folder or package | `@source "../node_modules/ui-lib";` |
| `@plugin` | Load a plugin | `@plugin "@tailwindcss/typography";` |
| `@reference` | Use theme and utilities inside a separate stylesheet (Vue, Svelte, CSS Modules) | `@reference "../app.css";` |
| `@config` | Load a legacy `tailwind.config.js` | `@config "./tailwind.config.js";` |
| `--alpha()` and `--spacing()` | Functions for opacity and spacing in CSS | `color: --alpha(var(--color-blue-500) / 50%);` |

```css
@layer components {
  .btn-primary {
    @apply inline-flex items-center rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-700;
  }
}
```

**Use `@apply` sparingly.** If a style repeats, make a **component** (a React or Vue component, or a template partial) instead of a CSS class.

### Reusing styles without duplication

| Technique | When to use |
|---|---|
| **Components** | The best way: write the classes once in a `Button` component and reuse it |
| **Loops** | Render a list from data, so the classes appear once |
| **Multi-cursor editing** | Edit repeated classes in several places at the same time |
| **`@layer components` with `@apply`** | Small, simple shared classes, or places with no component system |
| **`clsx` and `tailwind-merge`** | Combine and override classes in components |
| **`class-variance-authority` (CVA)** | Define component variants such as size and color |

```js
// A common helper: combine conditional classes and resolve conflicts
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs) {
  return twMerge(clsx(inputs));
}

// cn("px-4 py-2", isActive && "bg-blue-600", className)
```

### Writing class names that Tailwind can find

Tailwind finds classes by **scanning your files as plain text**. It does not run your code. That means class names must appear as **complete strings**.

```jsx
// Wrong: Tailwind cannot see "text-red-500" or "text-green-500" here
<p className={`text-${color}-500`}>Status</p>

// Right: write the full class names, and choose between them
const styles = {
  error: "text-red-500",
  success: "text-green-500",
};
<p className={styles[status]}>Status</p>
```

| Rule | Detail |
|---|---|
| Use full class names | Never build a class from pieces like `` `bg-${color}-500` `` |
| Map props to complete classes | Use an object or `if` to choose between full strings |
| Classes from outside your files | Use `@source`, or `@source inline("bg-red-500")` to force a class to be generated |


### What changed in v4 (migrating from v3)

| v3 | v4 |
|---|---|
| `@tailwind base;` `@tailwind components;` `@tailwind utilities;` | `@import "tailwindcss";` |
| `tailwind.config.js` | `@theme` in your CSS (a config file is optional, loaded with `@config`) |
| `content: [...]` paths | Automatic source detection (`@source` for extras) |
| `theme()` function | CSS variables such as `var(--color-red-500)` |
| `bg-opacity-50`, `text-opacity-*` | `bg-black/50` |
| `shadow-sm` and `shadow` | `shadow-xs` and `shadow-sm` |
| `rounded-sm` and `rounded` | `rounded-xs` and `rounded-sm` |
| `blur-sm` and `blur` | `blur-xs` and `blur-sm` |
| `outline-none` | `outline-hidden` (and `outline-none` now really removes the outline) |
| `ring` (3px) | `ring-3` (and `ring` is now 1px) |
| `flex-shrink-*`, `flex-grow-*` | `shrink-*`, `grow-*` |
| `overflow-ellipsis` | `text-ellipsis` |
| `bg-gradient-to-r` | `bg-linear-to-r` |
| Default border color `gray-200` | Default border color is `currentColor`: always set a color, such as `border-gray-200` |
| `!bg-red-500` (important at the start) | `bg-red-500!` (at the end) |
| Variants stack right to left | Variants stack left to right |
| `hover:` applies on touch devices too | `hover:` applies only on devices that support hover |
| Dark mode config `darkMode: "class"` | `@custom-variant dark (...)` |

Use the official upgrade tool, and review the result: `npx @tailwindcss/upgrade`. It needs Node.js 20 or later. Read the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide) before migrating a large project.

### Plugins and ecosystem

| Tool | Purpose |
|---|---|
| **@tailwindcss/typography** | The `prose` class styles rich text (blog posts, Markdown) |
| **@tailwindcss/forms** | A base style for form controls |
| **Headless UI** | Unstyled, accessible components (modals, menus) made for Tailwind |
| **shadcn/ui** | Copy-and-own components built with Tailwind and Radix UI |
| **daisyUI** | Component classes such as `btn` and `card` on top of Tailwind |
| **Tailwind CSS IntelliSense** | VS Code extension: autocomplete, hover previews and linting |
| **prettier-plugin-tailwindcss** | Sorts classes in a consistent order automatically |
| **Tailwind Play** | An online playground to try and share code |

### Performance

| Fact | Detail |
|---|---|
| **Only used CSS** | The generated file contains just the classes you use, so it stays small |
| **Fast builds** | The v4 engine is much faster than v3, especially for incremental builds |
| **No runtime** | Tailwind is plain CSS: nothing runs in the browser |
| **Production builds** | Your bundler minifies the CSS when you build for production |
| **Keep it small** | Avoid scanning huge folders (such as `node_modules`) unless needed with `@source` |

### Tooling overview

| Tool | Purpose |
|---|---|
| **Vite plugin or PostCSS plugin** | Runs Tailwind in your build |
| **VS Code and Tailwind CSS IntelliSense** | Autocomplete, previews and error hints |
| **Prettier with the Tailwind plugin** | Consistent class order |
| **ESLint (Tailwind plugin)** | Checks class names for mistakes |
| **Browser DevTools** | Inspect which utility sets which style |
| **`clsx`, `tailwind-merge`, CVA** | Class helpers for components |

---

<a id="checklist"></a>

## 3. Standard Checklist & Best Practices

### ✅ Core Features

- [ ] Installing Tailwind with the Vite plugin, PostCSS or the CLI
- [ ] `@import "tailwindcss";` and how Preflight resets styles
- [ ] Spacing, sizing and typography utilities
- [ ] Colors, opacity and gradients
- [ ] Flexbox and Grid utilities
- [ ] Borders, rounded corners, shadows and rings
- [ ] State variants (`hover:`, `focus:`, `disabled:`, `group-*`, `peer-*`)
- [ ] Responsive design with `sm:` to `2xl:`
- [ ] Dark mode with `dark:` and `@custom-variant`
- [ ] Transitions, transforms and animations
- [ ] Arbitrary values and variants
- [ ] Customizing the design with `@theme`
- [ ] `@layer`, `@apply` and `@utility`
- [ ] Container queries
- [ ] Plugins (typography, forms)
- [ ] Reusable components and class helpers (`clsx`, `tailwind-merge`)

### 🛠️ Setup Steps

- [ ] Install [Node.js](https://nodejs.org/) (a current LTS version)
- [ ] Install a code editor such as [VS Code](https://code.visualstudio.com/)
- [ ] Install the **Tailwind CSS IntelliSense** extension
- [ ] Create a Vite project: `npm create vite@latest my-app`
- [ ] Install Tailwind: `npm install tailwindcss @tailwindcss/vite`
- [ ] Add the plugin to `vite.config.js`
- [ ] Add `@import "tailwindcss";` to your main CSS file, and import that file
- [ ] Start the dev server and try a few classes
- [ ] Optional: add Prettier with `prettier-plugin-tailwindcss`

### 📋 Best Practices

**Writing Classes**
- [ ] Build mobile-first: write unprefixed classes first, then add `md:` and `lg:`
- [ ] Keep class lists readable: sort them with the Prettier plugin
- [ ] Always write complete class names, never build them from fragments
- [ ] Prefer the built-in scale over arbitrary values
- [ ] Always set a border color (`border-gray-200`), since the default is `currentColor`
- [ ] Use opacity modifiers like `bg-black/50` instead of old opacity utilities

**Structure & Reuse**
- [ ] Extract repeated markup into **components** instead of copying class lists
- [ ] Use `@apply` and `@layer components` only for small, simple cases
- [ ] Use `clsx` and `tailwind-merge` (a `cn` helper) in components that accept a `className`
- [ ] Use CVA when a component has several variants (size, color)
- [ ] Put your design decisions (colors, fonts, breakpoints) in `@theme`, not in many one-off values
- [ ] Group long class lists by purpose: layout, spacing, typography, color, states

**Design Consistency**
- [ ] Define brand colors once in `@theme` and reuse them
- [ ] Use the shared spacing scale for consistent rhythm
- [ ] Use a small set of font sizes and weights
- [ ] Use a limited set of shadows and corner radii

**Performance**
- [ ] Rely on automatic source detection, and use `@source` only for extra folders or packages
- [ ] Do not scan `node_modules` or build folders unnecessarily
- [ ] Build for production with your bundler so the CSS is minified
- [ ] Do not ship the Play CDN to production

**Accessibility**
- [ ] Keep a visible focus style: use `focus-visible:` rings or outlines, and never remove focus without a replacement
- [ ] Remember that `outline-none` now removes the outline completely: prefer `outline-hidden` with a custom focus style
- [ ] Check color contrast for text on every background (light and dark)
- [ ] Use `sr-only` for text meant only for screen readers
- [ ] Respect motion preferences with `motion-reduce:` on animations and transitions
- [ ] Use semantic HTML first, and add utilities on top
- [ ] Keep tap targets large enough on mobile
- [ ] Do not rely on color alone to show meaning

**Security**
- [ ] Never build class names from user input
- [ ] Use the Play CDN only for experiments, and never in production
- [ ] Install Tailwind and plugins from the official packages, and keep versions pinned
- [ ] Run `npm audit` and keep dependencies updated
- [ ] Remember that Tailwind only handles styling: it does not protect your app from injection, so keep escaping user content

**Quality & Maintenance**
- [ ] Use the IntelliSense extension to catch typos in class names
- [ ] Use the DevTools to see which utility produces which style
- [ ] Test the design at every breakpoint and in both light and dark mode
- [ ] Read the upgrade guide before moving a project between major versions

---

<a id="quickstart"></a>

## 4. Quick Start & Boilerplate Code

This starter is a small, responsive **landing page** built with Vite and Tailwind CSS v4. It demonstrates responsive layouts, a mobile menu, a card grid, dark mode with a toggle, custom theme colors with `@theme`, a reusable component class and accessible focus styles.

### Step 1: Create the project

```bash
npm create vite@latest tailwind-starter -- --template vanilla
cd tailwind-starter
npm install
npm install tailwindcss @tailwindcss/vite
```

Delete `src/counter.js` and any other example files from the template, then create or replace the files below.

### Folder layout

```
tailwind-starter/
├── index.html
├── vite.config.js
└── src/
    ├── main.js
    └── style.css
```

### `vite.config.js`

```js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

### `src/style.css`

```css
/* Load Tailwind: its reset (Preflight), theme and utilities */
@import "tailwindcss";

/* Dark mode applies when an ancestor has the "dark" class */
@custom-variant dark (&:where(.dark, .dark *));

/* Our own design tokens: each variable creates utilities such as bg-brand-600 */
@theme {
  --color-brand-50: oklch(0.97 0.02 260);
  --color-brand-500: oklch(0.62 0.19 260);
  --color-brand-600: oklch(0.55 0.2 260);
  --color-brand-700: oklch(0.48 0.19 260);
}

/* A small reusable class for the primary button */
@layer components {
  .btn-primary {
    @apply inline-flex items-center justify-center rounded-lg bg-brand-600 px-5 py-2.5 font-semibold text-white transition hover:bg-brand-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-brand-600;
  }
}
```

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tailwind CSS Starter</title>

    <!-- Apply the saved theme before the page paints, to avoid a flash -->
    <script>
      try {
        const saved = localStorage.getItem("theme");
        const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
        if (saved === "dark" || (!saved && prefersDark)) {
          document.documentElement.classList.add("dark");
        }
      } catch {
        // Storage can be unavailable: the page still works
      }
    </script>
  </head>

  <body class="min-h-screen bg-white text-slate-900 antialiased dark:bg-slate-950 dark:text-slate-100">
    <!-- Header and navigation -->
    <header class="border-b border-slate-200 dark:border-slate-800">
      <nav class="mx-auto flex max-w-5xl items-center justify-between px-4 py-4" aria-label="Main">
        <a href="#" class="text-lg font-bold text-brand-600 dark:text-brand-500">Tailwind Starter</a>

        <!-- Hidden on phones, shown from the md breakpoint up -->
        <ul class="hidden items-center gap-6 text-sm font-medium md:flex">
          <li><a href="#features" class="hover:text-brand-600">Features</a></li>
          <li><a href="#pricing" class="hover:text-brand-600">Pricing</a></li>
        </ul>

        <div class="flex items-center gap-2">
          <button
            id="theme-toggle"
            type="button"
            class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-brand-600 dark:border-slate-700 dark:hover:bg-slate-800"
          >
            Toggle theme
          </button>
          <!-- Visible on phones, hidden from the md breakpoint up -->
          <button
            id="menu-button"
            type="button"
            class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-brand-600 md:hidden dark:border-slate-700 dark:hover:bg-slate-800"
            aria-expanded="false"
            aria-controls="mobile-menu"
          >
            Menu
          </button>
        </div>
      </nav>

      <ul id="mobile-menu" class="hidden space-y-2 border-t border-slate-200 px-4 py-3 text-sm font-medium md:hidden dark:border-slate-800">
        <li><a href="#features" class="block py-1 hover:text-brand-600">Features</a></li>
        <li><a href="#pricing" class="block py-1 hover:text-brand-600">Pricing</a></li>
      </ul>
    </header>

    <main>
      <!-- Hero -->
      <section class="mx-auto max-w-5xl px-4 py-16 text-center sm:py-24">
        <h1 class="text-4xl font-bold tracking-tight text-balance sm:text-6xl">
          Build modern interfaces, <span class="text-brand-600 dark:text-brand-500">fast</span>
        </h1>
        <p class="mx-auto mt-6 max-w-2xl text-lg text-slate-600 dark:text-slate-400">
          Compose designs from small utility classes, right in your markup, with no CSS files to juggle.
        </p>
        <div class="mt-8 flex flex-col items-center justify-center gap-3 sm:flex-row">
          <a href="#pricing" class="btn-primary">Get started</a>
          <a
            href="#features"
            class="rounded-lg border border-slate-300 px-5 py-2.5 font-semibold hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-brand-600 dark:border-slate-700 dark:hover:bg-slate-800"
          >
            Learn more
          </a>
        </div>
      </section>

      <!-- Features: 1 column on phones, 2 on small screens, 3 on large screens -->
      <section id="features" class="mx-auto max-w-5xl px-4 py-12">
        <h2 class="text-2xl font-bold">Features</h2>
        <div class="mt-8 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <article class="rounded-xl border border-slate-200 bg-slate-50 p-6 transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <h3 class="font-semibold">Utility-first</h3>
            <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">Small classes that each do one job, combined to build any design.</p>
          </article>
          <article class="rounded-xl border border-slate-200 bg-slate-50 p-6 transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <h3 class="font-semibold">Responsive</h3>
            <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">Add a prefix like md: to change a style from a screen size and up.</p>
          </article>
          <article class="rounded-xl border border-slate-200 bg-slate-50 p-6 transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <h3 class="font-semibold">Dark mode</h3>
            <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">The dark: prefix styles the page for dark mode with no extra CSS.</p>
          </article>
        </div>
      </section>

      <!-- Pricing -->
      <section id="pricing" class="mx-auto max-w-5xl px-4 py-12">
        <h2 class="text-2xl font-bold">Pricing</h2>
        <div class="mx-auto mt-8 max-w-sm rounded-2xl border border-brand-500 p-8 shadow-lg">
          <h3 class="text-lg font-semibold">Starter</h3>
          <p class="mt-2 text-4xl font-bold">Free</p>
          <ul class="mt-6 space-y-2 text-sm text-slate-600 dark:text-slate-400">
            <li>Unlimited projects</li>
            <li>Responsive layouts</li>
            <li>Light and dark themes</li>
          </ul>
          <a href="#" class="btn-primary mt-8 w-full">Choose plan</a>
        </div>
      </section>
    </main>

    <footer class="mt-12 border-t border-slate-200 py-8 text-center text-sm text-slate-500 dark:border-slate-800">
      &copy; 2026 Tailwind Starter
    </footer>

    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

### `src/main.js`

```js
import "./style.css";

const root = document.documentElement;
const themeToggle = document.querySelector("#theme-toggle");
const menuButton = document.querySelector("#menu-button");
const mobileMenu = document.querySelector("#mobile-menu");

// Dark mode: add or remove the "dark" class and remember the choice
themeToggle.addEventListener("click", () => {
  const isDark = root.classList.toggle("dark");
  try {
    localStorage.setItem("theme", isDark ? "dark" : "light");
  } catch {
    // Storage can be unavailable: the toggle still works
  }
});

// Mobile menu: show or hide it, and keep aria-expanded in sync for screen readers
menuButton.addEventListener("click", () => {
  const isHidden = mobileMenu.classList.toggle("hidden");
  menuButton.setAttribute("aria-expanded", String(!isHidden));
});
```

### Step 2: Run and build

```bash
npm run dev        # start the dev server
npm run build      # create the production build in dist/
npm run preview    # test the production build locally
```

**What this starter demonstrates:** installing Tailwind v4 with the Vite plugin, `@import "tailwindcss"`, a custom palette with `@theme`, class-based dark mode with `@custom-variant`, a reusable `.btn-primary` with `@layer components` and `@apply`, mobile-first responsive layouts (`md:`, `sm:`, `lg:`), a responsive grid, state variants (`hover:`, `focus-visible:`), explicit border colors, transitions, and accessible focus styles and `aria-expanded`.

---

<a id="resources"></a>

## 5. Official Documentation & Resources

### 📚 Official Documentation

| Resource | Description | Link |
|---|---|---|
| Tailwind CSS Documentation | The official docs for every utility and feature | [![Tailwind Docs](https://img.shields.io/badge/Tailwind%20CSS-Docs-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/docs) |
| Installation | Setup guides for Vite, PostCSS, the CLI and frameworks | [![Installation](https://img.shields.io/badge/Tailwind%20CSS-Installation-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/docs/installation) |
| Upgrade Guide | Moving from v3 to v4 | [![Upgrade Guide](https://img.shields.io/badge/Tailwind%20CSS-Upgrade%20Guide-2F81F7?style=for-the-badge)](https://tailwindcss.com/docs/upgrade-guide) |
| Compatibility | Browser support and requirements | [![Compatibility](https://img.shields.io/badge/Tailwind%20CSS-Compatibility-F38020?style=for-the-badge)](https://tailwindcss.com/docs/compatibility) |
| Tailwind on GitHub | Source code, releases and discussions | [![GitHub](https://img.shields.io/badge/GitHub-tailwindlabs%2Ftailwindcss-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tailwindlabs/tailwindcss) |

### 🎓 Recommended Tutorials and Tools

| Resource | Description | Link |
|---|---|---|
| Tailwind Play | An online playground to try and share code | [![Play](https://img.shields.io/badge/Tailwind-Play-3FB950?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://play.tailwindcss.com/) |
| Tailwind CSS IntelliSense | VS Code extension with autocomplete and previews | [![IntelliSense](https://img.shields.io/badge/VS%20Code-IntelliSense-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) |
| Vite | The build tool used in the starter | [![Vite](https://img.shields.io/badge/Vite-Docs-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/guide/) |

### 🧰 Popular Component Libraries

| Resource | Description | Link |
|---|---|---|
| Headless UI | Unstyled, accessible components for Tailwind | [![Headless UI](https://img.shields.io/badge/Headless%20UI-Docs-66E3FF?style=for-the-badge&logoColor=black)](https://headlessui.com/) |
| shadcn/ui | Copy-and-own components built with Tailwind | [![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Docs-000000?style=for-the-badge)](https://ui.shadcn.com/) |
| daisyUI | Component classes on top of Tailwind | [![daisyUI](https://img.shields.io/badge/daisyUI-Docs-5A0EF8?style=for-the-badge)](https://daisyui.com/) |

### 🎮 Practice Platforms

| Resource | Description | Link |
|---|---|---|
| Frontend Mentor | Real-world UI challenges to build with Tailwind | [![Frontend Mentor](https://img.shields.io/badge/Frontend%20Mentor-Challenges-3F54A3?style=for-the-badge)](https://www.frontendmentor.io/challenges) |
| freeCodeCamp | Free front-end curriculum | [![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Practice-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/) |

### 🔗 Related Pages

<p align="center">
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Tailwind%20CSS-Cheat%20Sheet-F38020?style=for-the-badge" alt="Tailwind CSS Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Tailwind%20CSS-Notes-3FB950?style=for-the-badge" alt="Tailwind CSS Notes" /></a>
</p>