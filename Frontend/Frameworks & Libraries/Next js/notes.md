# 📝 Next.js Notes

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
</p>

> Study notes, mental models, common mistakes, practice exercises and mini projects to use alongside the Next.js docs. These notes target Next.js 16 with the App Router.

**Jump to:**
[Key Takeaways](#takeaways) · [Mental Models](#models) · [Common Mistakes](#mistakes) · [Quick Tips](#tips) · [Roadmap](#roadmap) · [Exercises](#exercises) · [Mini Projects](#projects) · [Self-Check](#selfcheck) · [Glossary](#glossary) · [FAQ](#faq)

---

<a id="takeaways"></a>

## 🧠 Key Takeaways

- Next.js is a **React framework**: React builds the interface, and Next.js adds routing, rendering, data loading, API endpoints and optimization
- **Folders become URLs**: a folder with a `page` file is a route, and a folder with a `route` file is an API endpoint
- Components are **Server Components by default**: they run on the server and send no component JavaScript to the browser
- Add `"use client"` only to the **small interactive pieces** that need state, effects or browser events
- **Fetch data on the server**, directly inside `async` components, and start independent requests in parallel
- `params`, `searchParams`, `cookies()` and `headers()` are **async**: always `await` them
- Using request-time data (cookies, headers, search params) makes a route **dynamic**
- Use **`loading.tsx`** and **`Suspense`** to stream a page, so users see content before slow data arrives
- Change data with **Server Actions**, and call `revalidatePath` afterwards so the screen updates
- Every Server Action and Route Handler is a **public endpoint**: validate input and check permissions inside each one
- The **proxy** (`proxy.ts`) is a quick first check, never the only security layer
- Since Next.js 15, `fetch` is **not cached by default**: caching is something you choose
- `NEXT_PUBLIC_` variables are **public**: never put secrets in them
- Keep Next.js and React **up to date**: security patches are released regularly
- Read the docs for **your exact version**, because Next.js changes quickly

---

<a id="models"></a>

## 🧭 Mental Models

### 1. Folders are URLs

The `app` folder is a map of your website. Every folder is a URL segment, and special files inside it decide what happens there.

```
app/
├── page.tsx              →  /
├── about/page.tsx        →  /about
├── blog/page.tsx         →  /blog
├── blog/[slug]/page.tsx  →  /blog/anything
└── api/health/route.ts   →  /api/health   (an API endpoint)
```

| File | Role |
|---|---|
| `page.tsx` | What the visitor sees at this URL |
| `layout.tsx` | A frame around the page and everything below it |
| `loading.tsx` | What to show while the page is loading |
| `error.tsx` | What to show if something breaks |
| `route.ts` | An API endpoint instead of a page |

### 2. The server is the default, the browser is an island

Think of a page as an **ocean of server-rendered content with small islands of interactivity**. Most of the page (text, lists, layout, data) stays on the server. Only the parts that react to the user (a like button, a form, a menu) become Client Components.

```
Page (Server)
├── Header (Server)
├── ArticleText (Server)          →  no JavaScript sent
├── LikeButton (Client)           →  "use client": an island
└── Comments (Server)
```

Ask for each component: **does it need state, an effect, or a browser event?** If not, leave it on the server.

### 3. Build time versus request time

| When | What can happen |
|---|---|
| **Build time** (`npm run build`) | Next.js pre-renders pages that are the same for everyone into static HTML |
| **Request time** (a visitor arrives) | Next.js renders pages that depend on the visitor or on fresh data |

A route becomes **dynamic** as soon as it uses something only known at request time: `cookies()`, `headers()` or `searchParams`. Everything else can be prepared in advance. Static pages are the fastest, so only go dynamic when you need to.

### 4. The server and client boundary is a network

A Server Component and a Client Component can be on different machines. Anything passed between them must **travel over the network**, so it must be plain data.

```tsx
// Server Component
export default async function Page() {
  const user = await getUser();

  // Fine: plain data (strings, numbers, arrays, objects)
  return <Profile name={user.name} tags={user.tags} />;

  // Not allowed: a function cannot travel from the server to the browser
  // return <Profile onSave={() => save()} />;
}
```

| Can cross the boundary | Cannot cross the boundary |
|---|---|
| Strings, numbers, booleans | Functions (except Server Actions) |
| Arrays and plain objects | Class instances |
| Dates | Database connections |
| Server Components as `children` | Anything holding secrets that must stay private |

### 5. `"use client"` marks a door, not a type

`"use client"` does not label one component. It marks a **door in the module tree**: that file and everything it imports belong to the client bundle.

```
page.tsx (Server)
└── imports Chat.tsx ("use client")      ← the door
        └── imports helpers.ts           ← now client code too
        └── imports Message.tsx          ← now client code too
```

Put the door **as deep as possible** and keep it small, so less code is sent to the browser.

### 6. Streaming: send the page in pieces

Without streaming, the visitor waits for the **slowest** data before seeing anything. With streaming, the fast parts appear immediately and slow parts fill in later.

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Dashboard</h1>                                  {/* appears instantly */}
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments />                                      {/* streams in when ready */}
      </Suspense>
    </>
  );
}
```

`loading.tsx` does the same for a whole route: it is shown instantly, then replaced by the real page.

### 7. Waterfalls versus parallel requests

Awaiting requests one after another makes every request wait for the previous one (a **waterfall**). If the requests do not depend on each other, start them together.

```tsx
// Slow: the second request waits for the first
const user = await getUser();
const posts = await getPosts();

// Fast: both run at the same time
const [user, posts] = await Promise.all([getUser(), getPosts()]);
```

### 8. A Server Action is a public door

A Server Action looks like a normal function, but Next.js turns it into an **HTTP endpoint** that anyone can call, not only your form. So it needs the same care as any API.

```
Browser form  →  Server Action  →  1. validate the input
                                   2. check who is calling and what they may do
                                   3. change the data
                                   4. revalidate what the screen shows
```

Never assume the input came from your own form, and never skip the permission check.

### 9. Know what is cached and what is fresh

Caching makes pages fast, and bad caching shows stale data. The idea to keep in mind:

| Question | Answer |
|---|---|
| Is a `fetch` cached by default? | **No**, since Next.js 15 |
| How do I make it fresh again after a change? | `revalidatePath`, or a tag based function |
| How do I cache something on purpose? | Opt in: `next.revalidate`, tags, or **Cache Components** with `"use cache"` |
| Where are the exact rules? | The Caching docs for your version, since this area changes often |

When data looks stale, ask: **what is cached here, and who refreshes it?**

### 10. The proxy is a bouncer, not a vault

`proxy.ts` (formerly `middleware.ts`) stands at the door and can redirect people who clearly should not enter, for example visitors with no session cookie. It is fast and useful, but it is not where security lives.

```
Visitor  →  proxy (quick check: is there a session?)
         →  page or Server Action
         →  data layer (the real check: is THIS user allowed to see THIS data?)
```

The real permission check always belongs **next to the data**.

### 11. Layouts stay alive

When a visitor moves between pages that share a layout, the layout is **not recreated**. It stays mounted and keeps its state. That makes layouts perfect for navigation bars, sidebars and providers. If you need a fresh start on every navigation, use a `template` instead.

### 12. Choose the right tool for a change

```
Triggered by a form or button in my own UI?        → Server Action
Called by another program (webhook, mobile app)?   → Route Handler (route.ts)
Needs a quick redirect or rewrite before the page? → proxy.ts
Just reading data to show on a page?               → fetch or query in a Server Component
```

### 13. State in the URL is shareable state

Filters, search terms, tabs and page numbers often belong in the **URL** (search params) rather than in React state. The URL can be bookmarked, shared and read on the server, so the page can render the right content right away.

```
/products?category=shoes&page=2   ←  the page shows exactly this, for anyone who opens the link
```

### 14. Upgrade often, in small steps

Next.js releases frequently, including security patches. Small, regular upgrades are easier than one huge jump. Read the upgrade guide, run the official codemod (`npx @next/codemod@canary upgrade latest`), then run your build and tests.

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Adding `"use client"` to every file | Keep components on the server by default, and mark only interactive ones |
| Using `useState` or `useEffect` in a Server Component | Move that part into a small Client Component |
| Fetching page data with `useEffect` | Fetch in a Server Component with `async` and `await` |
| Forgetting to `await` `params`, `searchParams`, `cookies()` or `headers()` | They are async: `const { slug } = await params;` |
| Fetching requests one after another | Use `Promise.all` for independent requests |
| Assuming `fetch` is cached | Since Next.js 15 it is not: opt in on purpose |
| Seeing stale data after a change | Call `revalidatePath` or a tag function after the mutation |
| Passing functions or class instances from Server to Client | Pass plain data, or use a Server Action |
| Importing server-only code (database, secrets) into a Client Component | Move it to the server and add `import "server-only"` |
| Trusting Server Action input | Validate every field on the server |
| No permission check inside a Server Action or Route Handler | Authorize in each one: they can be called directly |
| Relying on the proxy alone for security | Check permissions again in the data layer |
| Putting secrets in `NEXT_PUBLIC_` variables | Keep secrets without the prefix, on the server only |
| Changing a `NEXT_PUBLIC_` variable without rebuilding | Public variables are fixed at build time: rebuild |
| Using `next/router` in the App Router | Use `next/navigation` |
| Using `<a>` for internal links | Use `<Link>` for prefetching and no full reload |
| Using plain `<img>` for large images | Use `next/image` with `width`, `height` and `alt` |
| Remote images not showing | Add the host to `images.remotePatterns` in `next.config.ts` |
| Calling `redirect()` inside a `try` and `catch` | Call it outside, because it works by throwing |
| Using `cookies()` in the root layout without need | It makes every page dynamic |
| Hydration errors from `Date.now()` or `Math.random()` in render | Move that code into an effect, or calculate it on the server |
| Invalid HTML nesting (a `div` inside a `p`) | Fix the markup: it causes hydration mismatches |
| `window` or `document` is not defined | That code ran on the server: use it inside `useEffect` |
| `useSearchParams` breaking a static build | Wrap the component in `<Suspense>` |
| A `page.tsx` and a `route.ts` in the same folder | A route cannot be both: split them |
| No `loading.tsx` or `error.tsx` | Add them at useful levels for a better experience |
| Keeping data in memory in production | Use a real database: memory resets and is not shared across instances |
| Still using `middleware.ts` after upgrading | Rename it to `proxy.ts` and export a function named `proxy` |
| Expecting `next build` to lint your code in version 16 | Run ESLint yourself through an npm script |
| Starting a new project on the Pages Router | Use the App Router |
| Skipping upgrades | Keep Next.js and React on patched versions |

---

<a id="tips"></a>

## 💡 Quick Tips

- Start every new project with `npx create-next-app@latest my-app --yes`, then read what it generated
- Run `npm run build` and `npm run start` regularly: some problems appear only in production mode
- Read the build output: it shows which routes are static and which are dynamic
- Keep a `lib/` folder for data access and helpers, and keep database code out of components
- Use `import "server-only"` on files that must never reach the browser
- Use route groups, like `(marketing)` and `(app)`, to give sections different layouts without changing URLs
- Use private folders (`_components`) for code that should not become routes
- Put filters and search terms in the URL with `searchParams`
- Use `generateStaticParams` to pre-build pages for known dynamic routes
- Use `generateMetadata` for unique titles and descriptions on dynamic pages
- Add `loading.tsx` and `Suspense` early: streaming makes a big difference to how fast the site feels
- Use `next/dynamic` for heavy client-only components
- Store sessions in `HttpOnly` and `Secure` cookies, never in `localStorage`
- Use a validation library such as Zod to check Server Action and Route Handler input
- Use TypeScript: it catches wrong `params` and prop shapes early
- Use the React Developer Tools and your browser's Network tab to see what is sent to the browser
- Keep `.env.local` out of Git, and rotate any key that was ever exposed
- Test the main user flows with Playwright, and keep logic in plain functions that are easy to unit test
- Check [nextjs.org/docs](https://nextjs.org/docs) for the version you use before copying code from an older tutorial

---

<a id="roadmap"></a>

## 🗺️ Learning Roadmap

Learn **HTML, CSS, JavaScript and React** first. Then work through the stages in order.

**Stage 1: Foundations**
- [ ] Create a project with `create-next-app` and understand the files
- [ ] Run the dev server, build and production server
- [ ] The `app` folder: `layout.tsx` and `page.tsx`
- [ ] Routes, nested routes and `<Link>`
- [ ] Static assets in `public/` and `next/image`

**Stage 2: Routing**
- [ ] Dynamic routes (`[slug]`) and `params`
- [ ] Nested layouts and route groups
- [ ] `loading.tsx`, `error.tsx` and `not-found.tsx`
- [ ] Navigation hooks: `useRouter`, `usePathname`, `useSearchParams`
- [ ] `redirect` and `notFound`

**Stage 3: Server and Client Components**
- [ ] What runs where: Server versus Client Components
- [ ] `"use client"` and keeping the boundary small
- [ ] Passing data between server and client
- [ ] Composition: Server Components as `children` of Client Components
- [ ] `server-only` and keeping secrets safe

**Stage 4: Data**
- [ ] Fetching in Server Components
- [ ] Parallel requests and avoiding waterfalls
- [ ] Streaming with `Suspense`
- [ ] Connecting a database (SQLite or PostgreSQL with an ORM)
- [ ] Caching, `revalidatePath` and revalidation by tag
- [ ] Cache Components (`"use cache"`) once the basics feel natural

**Stage 5: Mutations and APIs**
- [ ] Forms and Server Actions
- [ ] `useActionState`, `useFormStatus` and `useOptimistic`
- [ ] Server-side validation (Zod)
- [ ] Route Handlers for APIs and webhooks
- [ ] Cookies, sessions and `proxy.ts`

**Stage 6: Production Quality**
- [ ] Metadata, `sitemap.ts`, `robots.ts` and Open Graph images
- [ ] `next/font`, `next/script` and image optimization
- [ ] Authentication and authorization (Auth.js or another library)
- [ ] Environment variables and configuration
- [ ] Testing: Vitest or Jest for logic, Playwright for flows
- [ ] Accessibility and Core Web Vitals
- [ ] Deployment: Vercel, a Node.js server or Docker
- [ ] Upgrading Next.js safely and following security releases

---

<a id="exercises"></a>

## 🧪 Practice Exercises

**🟢 Beginner**
- [ ] Create a Next.js app with Home, About and Contact pages and a shared navigation layout
- [ ] Add a custom `not-found.tsx` page
- [ ] Show a list of items from an array, with each item linking to its own page (`/items/[id]`)
- [ ] Add an image with `next/image` and a font with `next/font`
- [ ] Set a unique `title` and `description` for each page with `metadata`
- [ ] Add a small `LikeButton` Client Component to a Server Component page

**🟡 Intermediate**
- [ ] Fetch posts from a public API in a Server Component, and add `loading.tsx` and `error.tsx`
- [ ] Build a blog with a list page and a `[slug]` page, using `generateStaticParams` and `generateMetadata`
- [ ] Build a search page whose query lives in the URL (`?q=`), read on the server through `searchParams`
- [ ] Build a contact form with a Server Action, server-side validation and an error message
- [ ] Create `GET` and `POST` Route Handlers for a simple `/api/items` endpoint
- [ ] Use `Promise.all` and `Suspense` to load two slow data sources without a waterfall
- [ ] Save data in SQLite or PostgreSQL and call `revalidatePath` after adding an item

**🔴 Challenge**
- [ ] Add login with sessions in `HttpOnly` cookies, a protected `/dashboard`, and permission checks in the data layer
- [ ] Add a `proxy.ts` that redirects anonymous users, and confirm the data layer still blocks access without it
- [ ] Build an optimistic to-do list with `useOptimistic` and Server Actions
- [ ] Build a product page that mixes static content with a streamed, personalized section
- [ ] Add `sitemap.ts`, `robots.ts` and a generated Open Graph image
- [ ] Write a Playwright test that signs in, creates an item and checks that it appears
- [ ] Deploy the app, set production environment variables and check the Core Web Vitals

---

<a id="projects"></a>

## 🛠️ Mini Projects

| Project | Skills practiced | Level |
|---|---|---|
| Personal portfolio | Routing, layouts, `next/image`, metadata | 🟢 Beginner |
| Recipe or product catalog | Dynamic routes, `generateStaticParams`, static rendering | 🟢 Beginner |
| Markdown blog | File-based content, `generateMetadata`, sitemap | 🟡 Intermediate |
| Notes app with a database | Server Components, Server Actions, validation, revalidation | 🟡 Intermediate |
| Weather or movie search | Server fetching, search params, streaming, error states | 🟡 Intermediate |
| Link shortener | Route Handlers, redirects, database | 🟡 Intermediate |
| Feedback form with admin page | Forms, validation, cookies, protected route | 🟡 Intermediate |
| E-commerce store | Cart state, Server Actions, caching, checkout flow | 🔴 Challenge |
| SaaS dashboard | Authentication, authorization, charts, data layer | 🔴 Challenge |
| Real-time style chat or comments | Optimistic UI, polling or a realtime service, access control | 🔴 Challenge |

**How to approach each project**

1. Plan the **routes first** (URLs), then create the folder structure
2. Build the pages as **Server Components**, with static data
3. Connect real data on the server, and add `loading.tsx` and `error.tsx`
4. Add the **smallest possible** Client Components for interactivity
5. Add forms with **Server Actions**, validate input and revalidate afterwards
6. Add authentication and check permissions in the **data layer**
7. Add metadata, accessibility checks and the sitemap
8. Run `npm run build` and `npm run start`, test the main flows, then deploy

---

<a id="selfcheck"></a>

## ✅ Self-Check

You are comfortable with Next.js basics if you can:

- [ ] Explain what Next.js adds on top of React
- [ ] Create routes, dynamic routes and nested layouts with the `app` folder
- [ ] Explain the difference between a Server Component and a Client Component
- [ ] Decide where to place `"use client"` and keep the boundary small
- [ ] Explain why functions cannot be passed from a Server to a Client Component
- [ ] Fetch data in a Server Component, and load two sources in parallel
- [ ] Add `loading.tsx`, `Suspense` and `error.tsx` for a better user experience
- [ ] Explain what makes a route static and what makes it dynamic
- [ ] Explain why `params` and `cookies()` must be awaited
- [ ] Write a Server Action with validation, and revalidate after it changes data
- [ ] Explain why every Server Action needs its own permission check
- [ ] Choose between a Server Action and a Route Handler
- [ ] Explain what the proxy is for, and why it is not enough for security
- [ ] Explain what `NEXT_PUBLIC_` does and why secrets must never use it
- [ ] Set metadata and generate a sitemap
- [ ] Build, run in production mode and deploy a Next.js app
- [ ] Find out why data looks stale and fix it with revalidation

---

<a id="glossary"></a>

## 📖 Glossary

| Term | Meaning |
|---|---|
| **App Router** | The current Next.js router, built on the `app` folder and Server Components |
| **Pages Router** | The older router, built on the `pages` folder |
| **File-system routing** | Routes are created from folders and files |
| **Route segment** | One folder name in a URL path |
| **Dynamic route** | A route with a variable part, written as `[slug]` |
| **Route group** | A folder in parentheses that organizes files without changing the URL |
| **Layout** | Shared UI that wraps pages and stays mounted between navigations |
| **Template** | Like a layout, but recreated on every navigation |
| **Server Component** | A component that runs only on the server and sends no component JavaScript |
| **Client Component** | A component marked with `"use client"` that can use state, effects and events |
| **Client boundary** | The point where server code hands over to client code |
| **Serializable** | Plain data that can be sent over the network |
| **Static rendering** | Creating HTML at build time |
| **Dynamic rendering** | Creating HTML for each request |
| **Streaming** | Sending parts of a page as they become ready |
| **Suspense** | A React tool that shows a fallback while part of the page loads |
| **Hydration** | React attaching interactivity to server-rendered HTML in the browser |
| **Revalidation** | Refreshing cached data, by time, by path or by tag |
| **Cache Components** | An opt-in model for marking exactly what to cache, using `"use cache"` |
| **Server Action** | An async server function that forms and components can call to change data |
| **Route Handler** | A `route.ts` file that creates an HTTP API endpoint |
| **Proxy** | The `proxy.ts` file that runs before a request completes (formerly middleware) |
| **Metadata API** | The way to define titles, descriptions and social images |
| **`generateStaticParams`** | A function that tells Next.js which dynamic pages to pre-build |
| **Turbopack** | The default, fast bundler in current Next.js |
| **Environment variable** | A setting or secret read from `.env` files or the host |
| **`NEXT_PUBLIC_`** | The prefix that makes an environment variable public in the browser |
| **Standalone output** | A minimal server build, useful for Docker |
| **Static export** | Building the site into plain files with no server features |
| **Core Web Vitals** | Google's measurements of loading speed, interactivity and visual stability |

---

<a id="faq"></a>

## ❓ Frequently Asked Questions

**What is Next.js?**
A React framework for building full-stack web applications. It adds routing, server rendering, data loading, API endpoints and optimizations on top of React.

**What is the difference between React and Next.js?**
React is a library for building user interfaces. Next.js is a framework built on React that adds the missing pieces for a real application: routing, rendering on the server, backend endpoints and performance tools.

**Do I need to learn React before Next.js?**
Yes. Next.js is React with extra features. Components, props, state and hooks work exactly the same, so learn React first.

**What is the difference between the App Router and the Pages Router?**
The App Router (the `app` folder) is the current approach, with Server Components, nested layouts and streaming. The Pages Router (the `pages` folder) is the older approach and is still supported. Use the App Router for new projects.

**What is a Server Component?**
A component that runs only on the server. It can fetch data directly, use secrets and databases, and it sends no component JavaScript to the browser. It cannot use state, effects or event handlers.

**What is a Client Component?**
A component marked with `"use client"`. It runs in the browser (and is pre-rendered on the server for the first HTML), so it can use state, effects, event handlers and browser APIs.

**Why can't I use `useState` in my page?**
Pages are Server Components by default, and hooks like `useState` only work in Client Components. Move the interactive part into its own small component with `"use client"`.

**Why do I have to `await params`?**
In current Next.js, `params`, `searchParams`, `cookies()` and `headers()` are asynchronous, so the framework can prepare the rest of the page while they resolve. Use `const { slug } = await params;`.

**Is `fetch` cached by default?**
Not since Next.js 15. Requests are fresh unless you choose caching, with `next.revalidate`, tags, or the opt-in Cache Components model. Always check the Caching docs for your version.

**Why does my page show old data?**
Something in the chain is cached or pre-rendered. Check whether the route is static, whether you opted in to caching, and whether you called `revalidatePath` or a tag function after the change.

**What is the difference between a Server Action and a Route Handler?**
A Server Action is a function your own forms and components call to change data. A Route Handler is an HTTP endpoint (`route.ts`) meant for other programs, such as webhooks, mobile apps or public APIs.

**Are Server Actions secure by default?**
They are convenient, not automatically safe. Each Server Action is a public endpoint, so validate the input and check permissions inside every one.

**What is `proxy.ts`? Is it the same as middleware?**
Yes, in Next.js 16 `proxy.ts` replaces `middleware.ts`, and the exported function is named `proxy`. It runs before a request completes and suits redirects, rewrites and quick checks. Do not use it as your only security layer.

**What does `NEXT_PUBLIC_` mean?**
Environment variables with that prefix are inlined into the browser code and are visible to everyone. Variables without it stay on the server. Never put secrets in `NEXT_PUBLIC_` variables.

**What causes hydration errors?**
The HTML rendered on the server differs from what React renders in the browser. Common causes are `Date.now()` or `Math.random()` in render, browser-only values, and invalid HTML nesting. Move such code into an effect or compute it on the server.

**Can I fetch data in a Client Component?**
Yes, with a data library such as TanStack Query or SWR, or by passing data down from a Server Component. For most pages, fetching in a Server Component is simpler and faster.

**Do I need a database?**
Only if your app stores data. Next.js works with any database through an ORM or a query library. For learning, SQLite is a simple start. Do not keep production data in server memory.

**How do I add authentication?**
Next.js has no built-in auth. Use a maintained library (Auth.js, Clerk, Supabase Auth and others) or well-built session cookies. Check the session in the data layer, and use the proxy only for quick redirects.

**Can I deploy Next.js without Vercel?**
Yes. You can run it as a Node.js server (`npm run build` then `npm run start`), in Docker with `output: "standalone"`, or on other platforms that support it. Check each platform's documentation for supported features.

**What is a static export?**
Setting `output: "export"` builds your site into plain HTML, CSS and JavaScript files that any static host can serve. Server features, such as Server Actions and per-request rendering, are not available in this mode.

**What is Turbopack?**
The bundler Next.js uses by default in version 16, for faster development and builds. You can still use Webpack with the `--webpack` flag.

**Why does `next build` fail because of `useSearchParams`?**
On a statically rendered page, a component that reads the query string must be wrapped in a `<Suspense>` boundary. Add one around that component.

**Is Next.js good for SEO?**
Yes. Pages are rendered on the server or at build time, so search engines receive real HTML. Add unique titles and descriptions with the Metadata API, a sitemap and clean semantic markup.

**Should I use TypeScript with Next.js?**
It is strongly recommended. Typed `params`, props and data shapes catch many mistakes early, and the default `create-next-app` setup includes TypeScript.

**How often should I upgrade Next.js?**
Regularly. Security patches are released on a schedule, so keep Next.js and React on supported, patched versions. Read the upgrade guide and use the official codemod to make upgrades smaller and safer.

**Can I migrate from the Pages Router to the App Router?**
Yes, step by step. Both routers can live in the same project, so you can move one route at a time. Follow the official migration guide in the docs.

**What should I learn after Next.js?**
A database and an ORM, authentication, testing (Vitest and Playwright), accessibility, and deployment. Then build real projects, because that is where it all sticks.