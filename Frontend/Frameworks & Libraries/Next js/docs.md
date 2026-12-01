# ▲ Next.js Documentation

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A complete guide to Next.js: what it is, how routing, rendering and data work, Server and Client Components, best practices and a ready-to-use starter project.

## 📑 Contents

| # | Section | What's inside |
|---|---|---|
| 1 | [Executive Summary & Use Cases](#summary) | What Next.js is and when to use it |
| 2 | [Core Concepts & Architecture](#concepts) | App Router, file conventions, Server and Client Components, rendering, data, caching, Server Actions, configuration |
| 3 | [Standard Checklist & Best Practices](#checklist) | Features, setup steps, performance, accessibility and security tips |
| 4 | [Quick Start & Boilerplate Code](#quickstart) | A small, commented starter project |
| 5 | [Official Documentation & Resources](#resources) | Verified docs, tutorials and practice platforms |

---

<a id="summary"></a>

## 1. Executive Summary & Use Cases

**Next.js** is a free, open-source **React framework** for building full-stack web applications. It is created and maintained by Vercel. React gives you components and state, and Next.js adds everything around them: file-based routing, server rendering, data loading, API endpoints, image and font optimization, and a fast build system.

**Primary purpose:** build fast, SEO-friendly, production-ready React applications without assembling the tools yourself.

| What you get | How Next.js provides it |
|---|---|
| **Routing** | Folders and files become URLs (file-system routing) |
| **Rendering** | Static pages, server-rendered pages and streaming |
| **Data loading** | Fetch data directly inside server components |
| **Backend code** | Route Handlers and Server Actions in the same project |
| **Optimization** | Built-in image, font, script and code splitting support |
| **Tooling** | Turbopack bundler, TypeScript support, fast refresh |

### React versus Next.js

| | React (with Vite) | Next.js |
|---|---|---|
| **What it is** | A UI library | A full framework built on React |
| **Routing** | Add a router yourself | Built in |
| **Rendering** | Mostly in the browser | Server, static and browser |
| **SEO and first load** | Needs extra work | Strong by default |
| **Backend endpoints** | A separate server | Built in |
| **Setup** | You choose each tool | Opinionated defaults |

### When to use it

| Use it when | Example |
|---|---|
| SEO and fast first load matter | Marketing sites, blogs, e-commerce, documentation |
| You want one project for frontend and backend | A product with pages, forms and API endpoints |
| You need a mix of static and dynamic pages | A shop with static product pages and a live cart |
| You are building a full-stack React app | SaaS dashboards, content platforms |
| You want strong defaults for performance | Image, font and script optimization out of the box |

### When something simpler may be better

| Situation | Consider |
|---|---|
| A small, fully client-side tool with no SEO needs | React with Vite |
| A fully static content site | A static site generator, or Next.js with static export |
| A very small page | Plain HTML, CSS and JavaScript |

> **Note on versions:** this page targets **Next.js 16** (the 16.3 release line at the time of writing) with the **App Router**. It needs **Node.js 20.9 or later**. Next.js changes quickly, especially around caching, so check [nextjs.org/docs](https://nextjs.org/docs) for your exact version.

---

<a id="concepts"></a>

## 2. Core Concepts & Architecture

### How Next.js works

1. You write **React components** in files inside the `app` folder
2. Each folder with a `page` file becomes a **route** (a URL)
3. By default, components are **Server Components**: they run only on the server and send no component JavaScript to the browser
4. Components that need state, effects or browser events are marked with `"use client"` and become **Client Components**
5. At **build time** Next.js can pre-render pages into static HTML, and at **request time** it can render pages on the server
6. The browser receives HTML first (fast to display), then React makes the interactive parts work (**hydration**)

```
Request  →  Next.js server  →  Server Components render (data, database, secrets)
                             →  HTML + a compact component payload sent to the browser
                             →  Client Components hydrate and become interactive
```

### App Router versus Pages Router

Next.js has two routers. Use the **App Router** for new projects.

| | App Router (`app/`) | Pages Router (`pages/`) |
|---|---|---|
| **Status** | The current, recommended router | The older router, still supported |
| **Components** | Server Components by default | Client-side React components |
| **Data loading** | `async` components and `fetch` | `getStaticProps`, `getServerSideProps` |
| **Layouts** | Nested layouts built in | A custom `_app` file |
| **API endpoints** | `route.ts` files (Route Handlers) | `pages/api` files |
| **Streaming** | Built in with `loading.tsx` and Suspense | Limited |

Both can exist in the same project during a migration. This page covers the App Router.

### Project setup

| Requirement | Value |
|---|---|
| Node.js | 20.9 or later |
| TypeScript (optional) | 5.1 or later |
| Browsers | Chrome 111+, Edge 111+, Firefox 111+, Safari 16.4+ |

```bash
npx create-next-app@latest my-app --yes
cd my-app
npm run dev
```

The `--yes` flag accepts the recommended defaults: TypeScript, ESLint, Tailwind CSS, App Router, Turbopack and the `@/*` import alias. Run `npx create-next-app@latest my-app` without the flag to choose each option yourself. Open `http://localhost:3000`.

| Script | What it does |
|---|---|
| `npm run dev` | Starts the development server with fast refresh |
| `npm run build` | Creates an optimized production build |
| `npm run start` | Runs the production server (after a build) |

Next.js 16 uses **Turbopack** as the default bundler. To use Webpack instead, run `next dev --webpack` or `next build --webpack`. Starting with Next.js 16, `next build` no longer runs the linter, so run ESLint through your own npm script.

### Project structure

```
my-app/
├── app/                      # routes, layouts and components (App Router)
│   ├── layout.tsx            # root layout (required)
│   ├── page.tsx              # the home page (/)
│   ├── globals.css
│   ├── about/
│   │   └── page.tsx          # /about
│   ├── blog/
│   │   ├── page.tsx          # /blog
│   │   └── [slug]/
│   │       └── page.tsx      # /blog/any-post
│   └── api/
│       └── health/
│           └── route.ts      # /api/health
├── components/               # shared components
├── lib/                      # helpers, data access, utilities
├── public/                   # static files served from /
├── proxy.ts                  # runs before requests (optional)
├── next.config.ts            # framework configuration
├── .env.local                # secrets and settings (never commit)
└── package.json
```

You can also put your code inside a `src` folder.

### File conventions

Special file names have special meaning inside any route folder.

| File | Purpose |
|---|---|
| `page.tsx` | The UI of a route, and what makes the route public |
| `layout.tsx` | UI shared by a route and its children, kept between navigations |
| `template.tsx` | Like a layout, but a fresh instance on every navigation |
| `loading.tsx` | Instant loading UI, shown while the route streams in |
| `error.tsx` | Error UI for a route (must be a Client Component) |
| `global-error.tsx` | Error UI for the root layout |
| `not-found.tsx` | UI for a missing page, and for `notFound()` |
| `route.ts` | An API endpoint (Route Handler) |
| `default.tsx` | Fallback for parallel routes |
| `proxy.ts` | Code that runs before a request is completed (formerly `middleware.ts`) |
| `instrumentation.ts` | Server startup hooks for monitoring |
| `next.config.ts` | Framework configuration |
| `favicon.ico`, `opengraph-image`, `sitemap.ts`, `robots.ts` | Metadata and SEO files |

### Routing

| Folder name | Route | Notes |
|---|---|---|
| `app/page.tsx` | `/` | The home page |
| `app/about/page.tsx` | `/about` | A static route |
| `app/blog/[slug]/page.tsx` | `/blog/hello` | **Dynamic segment**: any single value |
| `app/docs/[...path]/page.tsx` | `/docs/a/b/c` | **Catch-all**: one or more segments |
| `app/shop/[[...path]]/page.tsx` | `/shop` and `/shop/a/b` | **Optional catch-all** |
| `app/(marketing)/pricing/page.tsx` | `/pricing` | **Route group**: parentheses organize files without changing the URL |
| `app/_components/` | not a route | **Private folder**: the underscore opts it out of routing |
| `app/@modal/` | slot | **Parallel routes**: render several pages in one layout |
| `app/(.)photo/[id]/` | modal route | **Intercepting routes**: show a route inside the current layout |

Only a folder that contains a `page` or `route` file is publicly accessible.

**Params are asynchronous.** In current Next.js, `params` and `searchParams` are Promises, so you must `await` them.

```tsx
// app/blog/[slug]/page.tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function BlogPost({ params, searchParams }: Props) {
  const { slug } = await params;
  const { page } = await searchParams;
  return <h1>Post: {slug} (page {page ?? "1"})</h1>;
}
```

The same applies to the request APIs `cookies()`, `headers()` and `draftMode()`: they are async and must be awaited.

### Layouts and templates

A **layout** wraps its route and everything below it. It stays mounted and keeps its state during navigation, which makes it ideal for headers, sidebars and providers.

```tsx
// app/layout.tsx: the root layout is required and must contain <html> and <body>
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```tsx
// app/dashboard/layout.tsx: a nested layout
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <section>
      <aside>Dashboard menu</aside>
      <div>{children}</div>
    </section>
  );
}
```

### Navigation

| Tool | Use |
|---|---|
| `<Link href="/about">` | The main way to navigate between pages. Prefetches routes and avoids a full reload |
| `useRouter()` | Navigate from code in a Client Component: `router.push("/")`, `router.back()`, `router.refresh()` |
| `usePathname()` | Read the current path in a Client Component |
| `useSearchParams()` | Read the query string in a Client Component |
| `redirect("/login")` | Redirect from a Server Component, Server Action or Route Handler |
| `notFound()` | Show the nearest `not-found` page |

```tsx
import Link from "next/link";

<Link href="/blog/hello">Read the post</Link>
<Link href="/about" prefetch={false}>About</Link>
```

```tsx
"use client";
import { usePathname, useRouter } from "next/navigation";

export default function Tabs() {
  const pathname = usePathname();
  const router = useRouter();
  return <button onClick={() => router.push("/")}>{pathname}</button>;
}
```

Import navigation hooks from `next/navigation` (not `next/router`, which belongs to the Pages Router).

### Server Components and Client Components

This is the most important idea in the App Router.

| | Server Component (default) | Client Component (`"use client"`) |
|---|---|---|
| **Runs on** | The server only | The server (for the first HTML) and the browser |
| **Can use** | `async`/`await`, databases, secrets, server-only code | State, effects, event handlers, browser APIs |
| **Cannot use** | `useState`, `useEffect`, `onClick`, `window` | Direct database access or secrets |
| **JavaScript sent to the browser** | None for the component | Yes |
| **Best for** | Fetching data, static content, layouts | Forms, buttons, interactive widgets |

```tsx
// Server Component: no directive needed
export default async function Posts() {
  const posts = await getPosts();         // runs on the server
  return (
    <ul>
      {posts.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

```tsx
// Client Component: add the directive at the very top of the file
"use client";
import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>Likes: {likes}</button>;
}
```

| Rule | Detail |
|---|---|
| **Keep the client boundary small** | Put `"use client"` only on the small interactive pieces, not on whole pages |
| **Server can import Client** | A Server Component can render Client Components |
| **Client cannot import Server** | A Client Component cannot import a Server Component, but can receive one as `children` or a prop |
| **Props must be serializable** | Server to Client props must be plain data (strings, numbers, arrays, objects), not functions or class instances |
| **Everything imported by a Client Component is client code** | The `"use client"` line marks a boundary for all the files it imports |

```tsx
// A Client Component can wrap Server Components passed as children
<ClientWrapper>
  <ServerContent />
</ClientWrapper>
```

**Keeping code on the server:** install the `server-only` package and add `import "server-only";` at the top of any file that must never reach the browser (database code, secrets). The build fails if a Client Component imports it.

### Rendering strategies

| Strategy | When the HTML is made | Good for |
|---|---|---|
| **Static** | At build time | Pages that are the same for everyone: marketing, docs, blog posts |
| **Dynamic** | At request time, for each visitor | Personalized or always-fresh pages |
| **Streaming** | Sent in chunks as parts become ready | Slow data: show the page quickly and fill in the rest |
| **Incremental revalidation** | Static pages refreshed in the background | Content that changes occasionally |
| **Cache Components** | A mix of static, cached and dynamic parts in one route | Fine-grained control (see the caching section) |

A route becomes **dynamic** when it uses request-time information, such as `cookies()`, `headers()` or `searchParams`.

### Data fetching

Fetch data **inside Server Components** with `async` and `await`. No `useEffect` and no loading state code is needed.

```tsx
type Post = { id: number; title: string };

export default async function Page() {
  const response = await fetch("https://api.example.com/posts");
  if (!response.ok) throw new Error("Failed to load posts");   // caught by error.tsx
  const posts: Post[] = await response.json();

  return (
    <ul>
      {posts.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

You can also query a database or call an ORM directly in a Server Component, because this code never reaches the browser.

```tsx
// Start independent requests together instead of one after another
const [user, posts] = await Promise.all([getUser(), getPosts()]);
```

**Streaming and loading states:**

```tsx
// app/dashboard/loading.tsx: shown instantly while the page loads
export default function Loading() {
  return <p>Loading dashboard...</p>;
}
```

```tsx
// Or stream one slow part with Suspense, and show the rest right away
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments />
      </Suspense>
    </>
  );
}
```

### Caching and revalidation

Caching is the area that changes most between versions, so treat this section as a guide and **check the Caching docs for your version**.

| Fact | Detail |
|---|---|
| **Uncached by default** | Since Next.js 15, `fetch` requests, GET Route Handlers and the client Router Cache are not cached by default |
| **Time-based** | `fetch(url, { next: { revalidate: 3600 } })` refreshes after an hour |
| **Tag-based** | `fetch(url, { next: { tags: ["posts"] } })` lets you refresh by tag |
| **On demand** | `revalidatePath("/blog")` (and `revalidateTag`) refresh cached data after a change |
| **Cache Components** | An opt-in model: enable `cacheComponents: true` in `next.config.ts`, then mark cacheable work with the `"use cache"` directive |
| **Dynamic by default direction** | Recent releases move toward dynamic rendering with no hidden, implicit caching |

```ts
// next.config.ts: opting in to Cache Components
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

```tsx
// With Cache Components enabled, cache a component or function explicitly
async function Products() {
  "use cache";
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

### Server Actions (mutations)

A **Server Action** is an async function that runs on the server and can be called from a form or a Client Component. It is the standard way to change data.

```ts
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function addTodo(formData: FormData) {
  const text = String(formData.get("text") ?? "").trim();
  if (text.length < 3) return;       // always validate on the server

  await saveTodo(text);
  revalidatePath("/todos");          // refresh the data shown on that page
}
```

```tsx
// A form works without any client JavaScript
import { addTodo } from "./actions";

export default function Page() {
  return (
    <form action={addTodo}>
      <input name="text" required />
      <button type="submit">Add</button>
    </form>
  );
}
```

For pending states and returned errors, use `useActionState` (from React) in a Client Component, as in the starter in section 4.

> **Security:** every Server Action is a public HTTP endpoint. Treat its inputs as untrusted, **validate** them, and **check that the user is allowed** to perform the action.

### Route Handlers (API endpoints)

A `route.ts` file creates an HTTP endpoint using the standard Web `Request` and `Response` APIs.

```ts
// app/api/items/route.ts
export async function GET() {
  const items = await getItems();
  return Response.json(items);
}

export async function POST(request: Request) {
  const body = await request.json();
  if (typeof body.name !== "string" || body.name.length === 0) {
    return Response.json({ error: "Name is required" }, { status: 400 });
  }
  const item = await createItem(body.name);
  return Response.json(item, { status: 201 });
}
```

```ts
// app/api/items/[id]/route.ts: dynamic params are a Promise
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return Response.json({ id });
}
```

Use a **Server Action** for changes triggered from your own UI. Use a **Route Handler** for webhooks, public APIs and endpoints called by other programs.

### Proxy (formerly Middleware)

The `proxy.ts` file at the root of the project runs **before** a request finishes. Use it for redirects, rewrites and light checks. (In older versions this file was called `middleware.ts`, which is now deprecated.)

```ts
// proxy.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  if (!request.cookies.has("session")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],     // only run for these paths
};
```

**Do not rely on the proxy alone for security.** Use it for quick, optimistic checks, and always verify permissions again where the data is read or changed.

### Metadata and SEO

```tsx
// Static metadata (in a layout or page)
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "My Site",
  description: "A short description for search results.",
  openGraph: { title: "My Site", images: ["/og.png"] },
};
```

```tsx
// Dynamic metadata
export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return { title: post.title, description: post.summary };
}
```

| Tool | Purpose |
|---|---|
| `metadata` and `generateMetadata` | Titles, descriptions, Open Graph and Twitter cards |
| `app/sitemap.ts` | Generate `sitemap.xml` |
| `app/robots.ts` | Generate `robots.txt` |
| `opengraph-image` | Generate social preview images |
| `generateStaticParams` | Pre-build dynamic pages at build time |

### Built-in optimizations

```tsx
import Image from "next/image";
import { Inter } from "next/font/google";
import Script from "next/script";

const inter = Inter({ subsets: ["latin"] });

<Image src="/hero.png" alt="A short, useful description" width={800} height={400} priority />
<body className={inter.className}>...</body>
<Script src="https://example.com/widget.js" strategy="lazyOnload" />
```

| Component | What it does |
|---|---|
| `next/image` | Resizes, compresses and lazy-loads images, and prevents layout shift. Remote images need `remotePatterns` in the config |
| `next/font` | Loads fonts with no layout shift and no external request at runtime |
| `next/script` | Controls when third-party scripts load (`beforeInteractive`, `afterInteractive`, `lazyOnload`) |
| `next/link` | Prefetches routes for instant navigation |

### Styling

| Option | Notes |
|---|---|
| **Global CSS** | Import `globals.css` in the root layout |
| **CSS Modules** | `import styles from "./Card.module.css"` gives locally scoped class names |
| **Tailwind CSS** | Included in the default setup from `create-next-app` |
| **Sass** | Install `sass` and use `.scss` files |
| **CSS-in-JS** | Works in Client Components, but libraries need Next.js support: check each library's docs |
| **Component libraries** | shadcn/ui, MUI and others work well with the App Router |

### Environment variables

```bash
# .env.local  (never commit this file)
DATABASE_URL=postgres://user:password@host/db     # server only
NEXT_PUBLIC_SITE_NAME=My Site                     # also sent to the browser
```

| Rule | Detail |
|---|---|
| Server only by default | Variables without a prefix are available only on the server |
| `NEXT_PUBLIC_` prefix | The value is **inlined into the browser bundle** and is public |
| Load order | `.env.local` overrides `.env`, and there are separate files per environment |
| Never expose secrets | Never put keys or passwords in `NEXT_PUBLIC_` variables |

```ts
const databaseUrl = process.env.DATABASE_URL;           // server code
const siteName = process.env.NEXT_PUBLIC_SITE_NAME;     // available everywhere
```

### Error handling

| File | Catches |
|---|---|
| `error.tsx` | Errors thrown while rendering a route segment (must be a Client Component) |
| `global-error.tsx` | Errors in the root layout |
| `not-found.tsx` | Missing pages and `notFound()` calls |

```tsx
// app/error.tsx
"use client";

export default function Error({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  return (
    <main>
      <h1>Something went wrong</h1>
      <button onClick={() => reset()}>Try again</button>
    </main>
  );
}
```

In production, error messages from the server are hidden from the browser, and only a `digest` reference is shown. For expected problems (such as invalid form input), **return** the error from the Server Action instead of throwing it.

### Authentication and authorization

Next.js does not include an auth system. Common choices are Auth.js, Clerk, Supabase Auth and others, or your own session handling with cookies.

| Layer | What to do |
|---|---|
| **Authentication** (who you are) | Create a session after login and store it in a secure, `HttpOnly` cookie |
| **Proxy** | Redirect anonymous users away from private routes (a fast first check) |
| **Data layer** | Verify the session and the user's permissions **every time** data is read or changed |
| **Server Actions and Route Handlers** | Authorize inside each one, since they are reachable directly |

### Configuration (`next.config.ts`)

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [{ protocol: "https", hostname: "images.example.com" }],
  },
  reactCompiler: true,           // automatic memoization (install babel-plugin-react-compiler)
};

export default nextConfig;
```

| Option | Purpose |
|---|---|
| `images.remotePatterns` | Allow optimized images from specific external hosts |
| `reactCompiler` | Turn on the React Compiler (stable support in Next.js 16) |
| `cacheComponents` | Opt in to the Cache Components model |
| `output: "standalone"` | A minimal server folder for Docker |
| `output: "export"` | Export a fully static site |
| `redirects`, `rewrites`, `headers` | Route-level rules |

### Deployment

| Option | Notes |
|---|---|
| **Vercel** | The simplest path: push to Git and deploy, with all features supported |
| **Node.js server** | Run `npm run build`, then `npm run start` on any server |
| **Docker** | Use `output: "standalone"` for a small image |
| **Static export** | `output: "export"` creates plain files for any static host, but server features (Server Actions, dynamic rendering, Route Handlers that need a server) are not available |
| **Other platforms** | Several hosts support Next.js: check each platform's documentation for supported features |

### Performance

| Technique | Use |
|---|---|
| Keep components on the server | Less JavaScript sent to the browser |
| Small client boundaries | Add `"use client"` only to interactive pieces |
| `next/image` and `next/font` | Faster loading and no layout shift |
| Streaming with `loading.tsx` and `Suspense` | Show content before slow data arrives |
| Static rendering and caching | Serve pages without recomputing them |
| `Promise.all` | Fetch independent data in parallel |
| Dynamic imports (`next/dynamic`) | Load heavy client components only when needed |
| Bundle analysis | Find large dependencies and remove or replace them |
| Core Web Vitals | Measure real performance in the browser and in production |

### Tooling overview

| Tool | Purpose |
|---|---|
| **create-next-app** | Creates a new project with recommended defaults |
| **Turbopack** | The default, fast bundler for development and builds |
| **ESLint** | Linting (run it through an npm script) |
| **TypeScript** | Types for props, params and data (version 5.1 or later) |
| **React Developer Tools** | Inspect components and performance |
| **Vitest, Jest, Playwright** | Unit, component and end-to-end testing |
| **Codemods** | `npx @next/codemod@canary upgrade latest` helps upgrade between versions |

---

<a id="checklist"></a>

## 3. Standard Checklist & Best Practices

### ✅ Core Features

- [ ] App Router and file-based routing
- [ ] `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx` and `not-found.tsx`
- [ ] Dynamic routes, route groups and private folders
- [ ] Awaiting `params`, `searchParams` and `cookies()`
- [ ] `<Link>` and the navigation hooks
- [ ] Server Components and Client Components
- [ ] Data fetching in Server Components
- [ ] Streaming with `loading.tsx` and `Suspense`
- [ ] Caching and revalidation basics
- [ ] Server Actions and forms
- [ ] Route Handlers (API endpoints)
- [ ] `proxy.ts` basics
- [ ] Metadata and SEO files
- [ ] `next/image`, `next/font` and `next/script`
- [ ] Environment variables
- [ ] Authentication and authorization patterns
- [ ] Deployment

### 🛠️ Setup Steps

- [ ] Install [Node.js](https://nodejs.org/) (version 20.9 or later, the LTS version is best)
- [ ] Install a code editor such as [VS Code](https://code.visualstudio.com/)
- [ ] Create a project: `npx create-next-app@latest my-app --yes`
- [ ] Start the dev server: `cd my-app` then `npm run dev`
- [ ] Open `http://localhost:3000` and edit `app/page.tsx`
- [ ] Install the **React Developer Tools** browser extension
- [ ] Add an `.env.local` file for secrets, and confirm it is in `.gitignore`
- [ ] Add a lint script (`eslint .`) because `next build` no longer runs the linter
- [ ] Optional: add Prettier, a testing setup and a database library

### 📋 Best Practices

**Components & Structure**
- [ ] Keep components as Server Components by default
- [ ] Add `"use client"` only to small interactive components, and as deep in the tree as possible
- [ ] Pass only plain, serializable data from Server to Client Components
- [ ] Use route groups and private folders to organize code without changing URLs
- [ ] Keep data access in a separate `lib/` layer, not scattered across components
- [ ] Use `import "server-only"` on files that must never reach the browser

**Data & Caching**
- [ ] Fetch data in Server Components, close to where it is used
- [ ] Fetch independent data in parallel with `Promise.all`
- [ ] Check `response.ok` after `fetch` and throw or handle errors
- [ ] Decide deliberately what is cached and how it is revalidated
- [ ] Call `revalidatePath` or `revalidateTag` after a mutation
- [ ] Read the caching docs for your exact Next.js version before relying on defaults

**Routing & UX**
- [ ] Add `loading.tsx` or `Suspense` boundaries for slow data
- [ ] Add `error.tsx` and `not-found.tsx` at useful levels
- [ ] Use `<Link>` instead of `<a>` for internal navigation
- [ ] Use `redirect()` and `notFound()` from the server instead of client-side checks
- [ ] Handle loading, error and empty states everywhere

**Performance**
- [ ] Use `next/image` with correct `width`, `height` and meaningful `alt` text
- [ ] Use `priority` only for the main above-the-fold image
- [ ] Use `next/font` instead of loading fonts from a stylesheet link
- [ ] Load heavy client-only code with `next/dynamic`
- [ ] Load third-party scripts with `next/script` and a suitable strategy
- [ ] Analyze the bundle and remove large, unused dependencies
- [ ] Test performance on the production build (`npm run build` and `npm run start`)

**SEO**
- [ ] Give every page a unique `title` and `description`
- [ ] Add Open Graph images for social sharing
- [ ] Generate `sitemap.xml` and `robots.txt`
- [ ] Use semantic HTML and one `h1` per page

**Accessibility**
- [ ] Use semantic elements (`main`, `nav`, `button`, headings in order)
- [ ] Add `alt` text to images and labels to every form field
- [ ] Make sure everything works with the keyboard
- [ ] Manage focus in modals and menus
- [ ] Set the `lang` attribute on `<html>`

**Security**
- [ ] Keep Next.js and React **up to date**, since security patches are released regularly
- [ ] Never put secrets in `NEXT_PUBLIC_` variables or Client Components
- [ ] Validate every Server Action and Route Handler input on the server
- [ ] Authorize in every Server Action, Route Handler and data function, not only in `proxy.ts`
- [ ] Store sessions in `HttpOnly`, `Secure` cookies, and never in `localStorage`
- [ ] Avoid `dangerouslySetInnerHTML` with user content, or sanitize the HTML first
- [ ] Add security headers and consider a Content Security Policy
- [ ] Never commit `.env.local`, and rotate any key that was exposed
- [ ] Run `npm audit` and review dependencies

**Quality & Testing**
- [ ] Use TypeScript for props, `params` and data shapes
- [ ] Run ESLint and Prettier
- [ ] Test components, Server Actions and key user flows (Vitest or Jest, plus Playwright for end-to-end)
- [ ] Run the build and the tests in CI before deploying

---

<a id="quickstart"></a>

## 4. Quick Start & Boilerplate Code

This starter is a small **notes app**. It demonstrates a Server Component page, a Client Component form with a **Server Action** and `useActionState`, a dynamic route with `generateMetadata`, `loading`, `error` and `not-found` pages, and a Route Handler.

### Step 1: Create the project

```bash
npx create-next-app@latest next-starter --yes
cd next-starter
npm run dev
```

Then create or replace the files below. The default `create-next-app` setup uses TypeScript and the `@/*` import alias, which the code uses.

### Folder layout

```
next-starter/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── NoteForm.tsx
│   ├── actions.ts
│   ├── globals.css
│   ├── loading.tsx
│   ├── error.tsx
│   ├── not-found.tsx
│   ├── notes/
│   │   └── [id]/
│   │       └── page.tsx
│   └── api/
│       └── notes/
│           └── route.ts
└── lib/
    └── notes.ts
```

### `lib/notes.ts`

```ts
export type Note = {
  id: string;
  text: string;
  createdAt: string;
};

export type FormState = { error?: string };

// Demo storage: it lives in server memory and resets when the server restarts.
// globalThis keeps one shared list across the separate bundles used in development.
// In a real app, use a database (for example PostgreSQL or SQLite).
const store = globalThis as unknown as { notes?: Note[] };
const notes: Note[] = (store.notes ??= []);

export function getNotes(): Note[] {
  return [...notes].reverse();            // newest first
}

export function getNote(id: string): Note | undefined {
  return notes.find((note) => note.id === id);
}

export function addNote(text: string): Note {
  const note: Note = {
    id: crypto.randomUUID(),
    text,
    createdAt: new Date().toISOString(),
  };
  notes.push(note);
  return note;
}
```

### `app/actions.ts`

```ts
"use server";   // every export in this file is a Server Action

import { revalidatePath } from "next/cache";
import { addNote, type FormState } from "@/lib/notes";

export async function createNote(
  previousState: FormState,
  formData: FormData
): Promise<FormState> {
  // Server Actions are public endpoints: always validate on the server
  const text = String(formData.get("text") ?? "").trim();

  if (text.length < 3) {
    return { error: "Please write at least 3 characters." };
  }
  if (text.length > 280) {
    return { error: "Please keep it under 280 characters." };
  }

  addNote(text);
  revalidatePath("/");        // refresh the home page so the new note appears
  return {};
}
```

### `app/NoteForm.tsx`

```tsx
"use client";   // a Client Component: it uses a hook

import { useActionState } from "react";
import { createNote } from "./actions";
import type { FormState } from "@/lib/notes";

const initialState: FormState = {};

export default function NoteForm() {
  // state: the last returned value, formAction: pass to <form action>, isPending: true while saving
  const [state, formAction, isPending] = useActionState(createNote, initialState);

  return (
    <form action={formAction} className="note-form">
      <label htmlFor="text">New note</label>
      <input id="text" name="text" required maxLength={280} autoComplete="off" />
      <button type="submit" disabled={isPending}>
        {isPending ? "Saving..." : "Add note"}
      </button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

### `app/page.tsx`

```tsx
import Link from "next/link";
import { getNotes } from "@/lib/notes";
import NoteForm from "./NoteForm";

// A Server Component: it runs on the server and can read data directly
export default function HomePage() {
  const notes = getNotes();

  return (
    <main>
      <h1>Notes</h1>

      <NoteForm />

      {notes.length === 0 ? (
        <p>No notes yet. Add your first one above.</p>
      ) : (
        <ul className="note-list">
          {notes.map((note) => (
            <li key={note.id}>
              <Link href={`/notes/${note.id}`}>{note.text}</Link>
            </li>
          ))}
        </ul>
      )}
    </main>
  );
}
```

### `app/notes/[id]/page.tsx`

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { notFound } from "next/navigation";
import { getNote } from "@/lib/notes";

// In current Next.js, params is a Promise
type Props = { params: Promise<{ id: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params;
  const note = getNote(id);
  return { title: note ? "Note" : "Note not found" };
}

export default async function NotePage({ params }: Props) {
  const { id } = await params;
  const note = getNote(id);

  if (!note) notFound();      // shows app/not-found.tsx

  return (
    <main>
      <h1>Note</h1>
      <p>{note.text}</p>
      <p>
        <time dateTime={note.createdAt}>
          {new Date(note.createdAt).toLocaleString("en-US")}
        </time>
      </p>
      <Link href="/">Back to all notes</Link>
    </main>
  );
}
```

### `app/api/notes/route.ts`

```ts
import { getNotes } from "@/lib/notes";

// A Route Handler: GET /api/notes
export async function GET() {
  return Response.json(getNotes());
}
```

### `app/layout.tsx`

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: { default: "Notes", template: "%s | Notes" },
  description: "A small Next.js starter project.",
};

// The root layout is required and must contain <html> and <body>
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

### `app/loading.tsx`

```tsx
// Shown automatically while a route is loading
export default function Loading() {
  return <p>Loading...</p>;
}
```

### `app/error.tsx`

```tsx
"use client";   // error boundaries must be Client Components

export default function Error({
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <main>
      <h1>Something went wrong</h1>
      <button onClick={() => reset()}>Try again</button>
    </main>
  );
}
```

### `app/not-found.tsx`

```tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <main>
      <h1>Page not found</h1>
      <Link href="/">Go home</Link>
    </main>
  );
}
```

### `app/globals.css`

Replace the generated file with this simple stylesheet:

```css
:root {
  --bg: #ffffff;
  --text: #1f2328;
  --surface: #f6f8fa;
  --primary: #0969da;
  font-family: system-ui, sans-serif;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0d1117;
    --text: #e6edf3;
    --surface: #161b22;
    --primary: #58a6ff;
  }
}

*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
}

main {
  max-width: 520px;
  margin: 2rem auto;
  padding: 0 1rem;
}

a { color: var(--primary); }

.note-form {
  display: grid;
  gap: 0.5rem;
  margin: 1rem 0;
}

.note-list {
  list-style: none;
  padding: 0;
}

.note-list li {
  background: var(--surface);
  padding: 0.6rem 0.8rem;
  border-radius: 8px;
  margin-bottom: 0.5rem;
}

button:focus-visible,
input:focus-visible,
a:focus-visible {
  outline: 3px solid var(--primary);
  outline-offset: 2px;
}
```

### Step 2: Build and run in production

```bash
npm run build
npm run start
```

Open `http://localhost:3000`, add a note, and visit `/api/notes` to see the Route Handler.

**What this starter demonstrates:** the App Router, a Server Component page, a Client Component form, a Server Action with server-side validation and `revalidatePath`, `useActionState` with a pending state, a dynamic route with an awaited `params` Promise and `generateMetadata`, `notFound()`, `loading`, `error` and `not-found` files, a Route Handler, and a root layout with metadata.

> **Remember:** the notes live in memory, so they disappear when the server restarts, and they are not shared between several server instances. Use a real database for anything beyond a demo.

---

<a id="resources"></a>

## 5. Official Documentation & Resources

### 📚 Official Documentation

| Resource | Description | Link |
|---|---|---|
| Next.js Documentation | The official docs for the App Router and Pages Router | [![Next.js Docs](https://img.shields.io/badge/Next.js-Docs-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/docs) |
| Installation | System requirements and project setup | [![Installation](https://img.shields.io/badge/Next.js-Installation-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/docs/app/getting-started/installation) |
| Upgrading to Next.js 16 | Breaking changes and the upgrade codemod | [![Upgrade](https://img.shields.io/badge/Next.js%2016-Upgrade%20Guide-2F81F7?style=for-the-badge)](https://nextjs.org/docs/app/guides/upgrading/version-16) |
| Next.js Blog | Release notes and security updates | [![Blog](https://img.shields.io/badge/Next.js-Blog-F38020?style=for-the-badge)](https://nextjs.org/blog) |
| Next.js on GitHub | Source code, issues and discussions | [![GitHub](https://img.shields.io/badge/GitHub-vercel%2Fnext.js-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vercel/next.js) |

### 🎓 Recommended Tutorials

| Resource | Description | Link |
|---|---|---|
| Learn Next.js | The official free course | [![Learn Next.js](https://img.shields.io/badge/Learn-Next.js%20Course-3FB950?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/learn) |
| React Documentation | Next.js builds on React: learn React first | [![React Docs](https://img.shields.io/badge/React-Docs-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/) |
| React: Server Components | The ideas behind Server and Client Components | [![Server Components](https://img.shields.io/badge/React-Server%20Components-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/reference/rsc/server-components) |

### 🎮 Practice Platforms

| Resource | Description | Link |
|---|---|---|
| Frontend Mentor | Real-world UI challenges you can build with Next.js | [![Frontend Mentor](https://img.shields.io/badge/Frontend%20Mentor-Challenges-3F54A3?style=for-the-badge)](https://www.frontendmentor.io/challenges) |
| freeCodeCamp | Free front-end curriculum | [![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Practice-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/) |

### 🔗 Related Pages

<p align="center">
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Next.js-Cheat%20Sheet-F38020?style=for-the-badge" alt="Next.js Cheat Sheet" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Next.js-Notes-3FB950?style=for-the-badge" alt="Next.js Notes" /></a>
</p>