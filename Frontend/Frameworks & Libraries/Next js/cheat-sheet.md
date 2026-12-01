# ⚡ Next.js Cheat Sheet

<p align="center">
  <a href="https://github.com/PrashUpdates/devbase/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A quick reference for Next.js 16 with the App Router: routing, components, data, caching, Server Actions, API endpoints, metadata, configuration and ready-to-copy patterns.

**Jump to:**
[Setup](#setup) · [Structure](#structure) · [Routing](#routing) · [Pages & Layouts](#layouts) · [Navigation](#navigation) · [Server vs Client](#components) · [Data Fetching](#fetching) · [Caching](#caching) · [Server Actions](#actions) · [Route Handlers](#handlers) · [Cookies & Headers](#cookies) · [Proxy](#proxy) · [Metadata & SEO](#metadata) · [Images, Fonts, Scripts](#assets) · [Styling](#styling) · [Env Variables](#env) · [Errors & Loading](#errors) · [Config](#config) · [Auth](#auth) · [TypeScript](#typescript) · [Deployment](#deploy) · [Testing](#testing) · [Snippets](#snippets) · [Common Errors](#warnings) · [Mistakes](#mistakes)

---

<a id="setup"></a>

## 🧱 Setup & Commands

| Task | Command |
|---|---|
| Create an app with the defaults | `npx create-next-app@latest my-app --yes` |
| Create an app and choose options | `npx create-next-app@latest my-app` |
| Start the dev server | `npm run dev` |
| Use another port | `npx next dev -p 4000` |
| Production build | `npm run build` |
| Run the production server | `npm run start` |
| Use Webpack instead of Turbopack | `next dev --webpack` or `next build --webpack` |
| Show environment info (for bug reports) | `npx next info` |
| Upgrade with the codemod | `npx @next/codemod@canary upgrade latest` |
| Update manually | `npm install next@latest react@latest react-dom@latest` |

| Requirement | Value |
|---|---|
| Node.js | 20.9 or later |
| TypeScript (optional) | 5.1 or later |
| Browsers | Chrome 111+, Edge 111+, Firefox 111+, Safari 16.4+ |

| `package.json` script | Value |
|---|---|
| `dev` | `next dev` |
| `build` | `next build` |
| `start` | `next start` |
| `lint` | `eslint .` (since Next.js 16, `next build` does not run the linter) |

**Remember:** Turbopack is the default bundler in Next.js 16. Next.js ships fast, so check the docs for your exact version.

---

<a id="structure"></a>

## 🗂️ Project Structure & File Conventions

```
my-app/
├── app/
│   ├── layout.tsx          # root layout (required)
│   ├── page.tsx            # /
│   ├── loading.tsx
│   ├── error.tsx
│   ├── not-found.tsx
│   ├── globals.css
│   ├── blog/
│   │   ├── page.tsx        # /blog
│   │   └── [slug]/page.tsx # /blog/:slug
│   └── api/health/route.ts # /api/health
├── components/
├── lib/
├── public/                 # static files served from /
├── proxy.ts                # runs before requests (optional)
├── next.config.ts
├── .env.local
└── package.json
```

| File | Purpose |
|---|---|
| `page.tsx` | The UI of a route, and what makes it public |
| `layout.tsx` | Shared UI, kept between navigations |
| `template.tsx` | Like a layout, but recreated on every navigation |
| `loading.tsx` | Instant loading UI while the route streams |
| `error.tsx` | Error UI for a segment (a Client Component) |
| `global-error.tsx` | Error UI for the root layout |
| `not-found.tsx` | UI for missing pages and `notFound()` |
| `route.ts` | An API endpoint (Route Handler) |
| `default.tsx` | Fallback for parallel routes |
| `proxy.ts` | Code that runs before a request completes (formerly `middleware.ts`) |
| `instrumentation.ts` | Server startup hooks for monitoring |
| `next.config.ts` | Framework configuration |
| `sitemap.ts`, `robots.ts` | Generated `sitemap.xml` and `robots.txt` |
| `favicon.ico`, `opengraph-image` | Icons and social preview images |

You can place code inside a `src/` folder. Only folders with a `page` or `route` file are public.

---

<a id="routing"></a>

## 🧭 Routing

| Folder name | URL | Notes |
|---|---|---|
| `app/page.tsx` | `/` | Home |
| `app/about/page.tsx` | `/about` | Static route |
| `app/blog/[slug]/page.tsx` | `/blog/hello` | Dynamic segment |
| `app/docs/[...path]/page.tsx` | `/docs/a/b/c` | Catch-all (one or more segments) |
| `app/shop/[[...path]]/page.tsx` | `/shop` and `/shop/a/b` | Optional catch-all |
| `app/(marketing)/pricing/page.tsx` | `/pricing` | Route group: parentheses are not part of the URL |
| `app/_components/Card.tsx` | not a route | Private folder: the underscore opts out of routing |
| `app/@modal/` | slot | Parallel route: several pages in one layout |
| `app/(.)photo/[id]/` | modal | Intercepting route: show a route inside the current layout |

### Dynamic params are async

```tsx
// app/blog/[slug]/page.tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function Post({ params, searchParams }: Props) {
  const { slug } = await params;
  const { page = "1" } = await searchParams;
  return <h1>{slug}, page {page}</h1>;
}
```

```tsx
// Pre-build dynamic pages at build time
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({ slug: post.slug }));
}
```

| Route type | Behavior |
|---|---|
| Uses `params` only | Can be pre-rendered with `generateStaticParams` |
| Uses `searchParams`, `cookies()` or `headers()` | Rendered per request (dynamic) |

---

<a id="layouts"></a>

## 📄 Pages, Layouts & Templates

```tsx
// app/layout.tsx: required, must contain <html> and <body>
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
      <aside>Menu</aside>
      <div>{children}</div>
    </section>
  );
}
```

| Concept | Behavior |
|---|---|
| Layout | Stays mounted and keeps state while navigating between its children |
| Template | A new instance on every navigation (state resets) |
| Nesting | Layouts wrap pages from the outside in |
| Passing data | A layout and its page cannot pass props to each other: fetch the data where it is needed |
| Route groups | Use `(group)` folders to give different sections different layouts |

---

<a id="navigation"></a>

## 🔗 Navigation

```tsx
import Link from "next/link";

<Link href="/about">About</Link>
<Link href={`/blog/${post.slug}`}>{post.title}</Link>
<Link href="/dashboard" prefetch={false}>Dashboard</Link>
<Link href="/settings" replace>Settings</Link>
```

```tsx
"use client";
import { usePathname, useRouter, useSearchParams, useParams } from "next/navigation";

const router = useRouter();
router.push("/dashboard");      // go to a page
router.replace("/login");       // replace the history entry
router.back();                  // go back
router.refresh();               // re-fetch the current route's server data

const pathname = usePathname();          // "/blog/hello"
const searchParams = useSearchParams();  // read the query string
const params = useParams();              // { slug: "hello" }
```

| Tool | Where | Purpose |
|---|---|---|
| `<Link>` | Anywhere | Navigate with prefetching and no full reload |
| `useRouter()` | Client Component | Navigate from code |
| `usePathname()` | Client Component | Current path |
| `useSearchParams()` | Client Component | Current query string |
| `useParams()` | Client Component | Current dynamic params |
| `redirect(url)` | Server Component, Server Action, Route Handler | Redirect (temporary) |
| `permanentRedirect(url)` | Same | Permanent redirect |
| `notFound()` | Server code | Show the nearest `not-found` page |

```tsx
import { redirect, notFound } from "next/navigation";

const post = await getPost(slug);
if (!post) notFound();
if (!post.published) redirect("/blog");
```

Import navigation tools from `next/navigation` (not `next/router`, which belongs to the Pages Router). `redirect()` works by throwing, so do not call it inside a `try` block that catches everything.

---

<a id="components"></a>

## 🧩 Server vs Client Components

| | Server Component (default) | Client Component |
|---|---|---|
| Directive | None | `"use client"` at the top of the file |
| Runs on | The server | Server (first HTML) and browser |
| Can use | `async`/`await`, database, secrets, `server-only` code | `useState`, `useEffect`, event handlers, browser APIs |
| Cannot use | State, effects, `onClick`, `window` | Direct database access, secrets |
| JavaScript sent to the browser | None for the component | Yes |

```tsx
// Server Component
export default async function Posts() {
  const posts = await getPosts();
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

```tsx
// Client Component
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

| Rule | Detail |
|---|---|
| Keep the client boundary small | Put `"use client"` only on interactive pieces, as deep as possible |
| Server can render Client | A Server Component can import and render Client Components |
| Client cannot import Server | But it can receive a Server Component as `children` or a prop |
| Props must be serializable | Plain data only: strings, numbers, arrays, objects (no functions or class instances) |
| Imports become client code | Everything a `"use client"` file imports joins the client bundle |
| Context providers | Must be Client Components: wrap them in a small client file and render `children` inside |

```tsx
// Keep server-only code out of the browser
import "server-only";      // npm install server-only
// A Client Component that imports this file causes a build error
```

```tsx
// providers.tsx
"use client";
export default function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider>{children}</ThemeProvider>;
}
```

---

<a id="fetching"></a>

## 🌍 Data Fetching

```tsx
type Post = { id: number; title: string };

export default async function Page() {
  const response = await fetch("https://api.example.com/posts");
  if (!response.ok) throw new Error("Failed to load posts");   // caught by error.tsx
  const posts: Post[] = await response.json();

  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

```tsx
// Direct database or ORM call in a Server Component
const user = await db.user.findUnique({ where: { id } });

// Parallel requests
const [user, posts] = await Promise.all([getUser(), getPosts()]);
```

### Streaming and loading UI

```tsx
// app/dashboard/loading.tsx: shown instantly while the page loads
export default function Loading() {
  return <p>Loading...</p>;
}
```

```tsx
// Stream one slow part, show the rest immediately
import { Suspense } from "react";

<Suspense fallback={<p>Loading comments...</p>}>
  <Comments />
</Suspense>
```

| Need | Use |
|---|---|
| Whole-page loading state | `loading.tsx` |
| Loading state for one part | `<Suspense fallback={...}>` |
| Fetch in a Client Component | A data library (TanStack Query or SWR), or pass data from a Server Component |
| Avoid slow request chains | Start independent requests together with `Promise.all` |

---

<a id="caching"></a>

## 🗃️ Caching & Revalidation

*Caching changes often between versions: check the Caching docs for yours.*

| Fact | Detail |
|---|---|
| Default | Since Next.js 15, `fetch`, GET Route Handlers and the client Router Cache are **not cached by default** |
| Time-based | `fetch(url, { next: { revalidate: 3600 } })` |
| Tag-based | `fetch(url, { next: { tags: ["posts"] } })` |
| Force fresh | `fetch(url, { cache: "no-store" })` |
| Force cache | `fetch(url, { cache: "force-cache" })` |

```tsx
// Refresh data after a change (in a Server Action or Route Handler)
import { revalidatePath, revalidateTag } from "next/cache";

revalidatePath("/blog");            // refresh one path
revalidatePath("/blog/[slug]", "page");
revalidateTag("posts");             // refresh everything with a tag (check the docs for the exact signature in your version)
```

| API | Purpose |
|---|---|
| `revalidatePath(path)` | Refresh the cached data for a route |
| `revalidateTag(tag)` | Refresh cached data by tag |
| `updateTag(tag)` | Refresh by tag inside a Server Action so the user sees their own change right away (Next.js 16) |
| `refresh()` | Refresh uncached data from inside a Server Action (Next.js 16) |
| `router.refresh()` | Refresh the current route from a Client Component |

### Cache Components (opt-in)

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

```tsx
import { cacheLife, cacheTag } from "next/cache";

async function Products() {
  "use cache";                 // cache this component or function
  cacheLife("hours");          // how long it stays fresh
  cacheTag("products");        // so you can revalidate it by tag
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

With Cache Components on, you choose exactly what is cached, and request-time work should sit inside `Suspense`. Recent releases move toward dynamic rendering with no hidden, implicit caching.

---

<a id="actions"></a>

## ⚡ Server Actions

```ts
// app/actions.ts
"use server";                       // every export is a Server Action

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
  const title = String(formData.get("title") ?? "").trim();
  if (title.length < 3) return;     // always validate on the server

  await savePost(title);
  revalidatePath("/blog");
  redirect("/blog");                // call redirect outside of try and catch
}
```

```tsx
// Use it as a form action: works even before client JavaScript loads
import { createPost } from "./actions";

<form action={createPost}>
  <input name="title" required />
  <button type="submit">Create</button>
</form>
```

```tsx
// Inline Server Action inside a Server Component
export default function Page() {
  async function create(formData: FormData) {
    "use server";
    await savePost(String(formData.get("title")));
  }
  return <form action={create}>...</form>;
}
```

```tsx
// Pass extra arguments with bind
const updateUserWithId = updateUser.bind(null, userId);
<form action={updateUserWithId}>...</form>
```

### Pending state and returned errors

```tsx
"use client";
import { useActionState } from "react";
import { useFormStatus } from "react-dom";
import { createPost } from "./actions";

type State = { error?: string };

export default function Form() {
  const [state, formAction, isPending] = useActionState(createPost, {} as State);
  return (
    <form action={formAction}>
      <input name="title" required />
      <button disabled={isPending}>{isPending ? "Saving..." : "Save"}</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}

// A separate submit button that reads the pending state of its parent form
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Sending..." : "Send"}</button>;
}
```

```ts
// With useActionState, the action receives the previous state first
export async function createPost(previous: State, formData: FormData): Promise<State> {
  const title = String(formData.get("title") ?? "").trim();
  if (title.length < 3) return { error: "At least 3 characters, please." };
  await savePost(title);
  revalidatePath("/blog");
  return {};
}
```

| Rule | Detail |
|---|---|
| Public endpoints | Every Server Action can be called directly: validate and authorize inside each one |
| `"use server"` files | Can only export async functions |
| Serializable arguments | Arguments and results must be plain data |
| After a change | Call `revalidatePath` or a tag function so the screen updates |
| Expected errors | **Return** them (for example field messages) instead of throwing |
| `useOptimistic` | Show the expected result instantly while the action runs |

---

<a id="handlers"></a>

## 🔌 Route Handlers (API Endpoints)

```ts
// app/api/items/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  const q = request.nextUrl.searchParams.get("q") ?? "";
  const items = await searchItems(q);
  return NextResponse.json(items);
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
  const item = await getItem(id);
  if (!item) return Response.json({ error: "Not found" }, { status: 404 });
  return Response.json(item);
}

export async function DELETE(request: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  await deleteItem(id);
  return new Response(null, { status: 204 });
}
```

| Supported methods | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` |
|---|---|

| Request helper | Code |
|---|---|
| JSON body | `await request.json()` |
| Form data | `await request.formData()` |
| Text body | `await request.text()` |
| Query string | `request.nextUrl.searchParams.get("q")` |
| Headers | `request.headers.get("authorization")` |
| Cookies | `request.cookies.get("session")?.value` |

| Response helper | Code |
|---|---|
| JSON | `Response.json(data, { status: 200 })` |
| Redirect | `NextResponse.redirect(new URL("/login", request.url))` |
| Custom headers | `new Response(body, { headers: { "Content-Type": "text/plain" } })` |
| Empty | `new Response(null, { status: 204 })` |

**Use a Server Action** for changes triggered by your own UI. **Use a Route Handler** for webhooks, public APIs and endpoints called by other programs. A `route.ts` and a `page.tsx` cannot share the same route.

---

<a id="cookies"></a>

## 🍪 Cookies & Headers

```ts
import { cookies, headers } from "next/headers";

// Both are async in current Next.js
const cookieStore = await cookies();
const theme = cookieStore.get("theme")?.value;

const headerList = await headers();
const userAgent = headerList.get("user-agent");
```

```ts
// Setting and deleting cookies works only in Server Actions and Route Handlers
cookieStore.set("session", token, {
  httpOnly: true,         // not readable by JavaScript in the browser
  secure: true,           // only sent over HTTPS
  sameSite: "lax",
  maxAge: 60 * 60 * 24 * 7,
  path: "/",
});

cookieStore.delete("session");
```

Using `cookies()` or `headers()` makes a route **dynamic** (rendered per request).

---

<a id="proxy"></a>

## 🚦 Proxy (formerly Middleware)

```ts
// proxy.ts (at the project root, next to app/)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  if (!request.cookies.has("session")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],          // only run for these paths
};
```

```ts
// Skip static files and API routes
export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

| Use the proxy for | Do not use it for |
|---|---|
| Redirects and rewrites | Slow data fetching |
| Quick, optimistic checks (is there a session cookie?) | Being the **only** place that checks permissions |
| Adding or changing headers | Heavy computation |

In older versions this file is `middleware.ts` with a `middleware` function. That name is deprecated in Next.js 16.

---

<a id="metadata"></a>

## 🔎 Metadata & SEO

```tsx
import type { Metadata } from "next";

// Static metadata (layout or page)
export const metadata: Metadata = {
  metadataBase: new URL("https://example.com"),
  title: { default: "My Site", template: "%s | My Site" },
  description: "A short description for search results.",
  openGraph: { title: "My Site", images: ["/og.png"] },
};
```

```tsx
// Dynamic metadata
export async function generateMetadata(
  { params }: { params: Promise<{ slug: string }> }
): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return { title: post.title, description: post.summary };
}
```

```ts
// app/sitemap.ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [{ url: "https://example.com", lastModified: new Date() }];
}
```

```ts
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: "*", allow: "/" },
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

| Item | How |
|---|---|
| Title template | `title: { template: "%s | Site" }` in a layout, then each page sets its own `title` |
| Social image | `opengraph-image` file, or `openGraph.images` |
| Favicon | `app/favicon.ico` |
| Canonical URL | `alternates: { canonical: "/blog" }` |
| Block indexing | `robots: { index: false }` |

---

<a id="assets"></a>

## 🖼️ Images, Fonts & Scripts

```tsx
import Image from "next/image";

<Image src="/hero.png" alt="A useful description" width={800} height={400} priority />

// Fill a parent that has position: relative
<div style={{ position: "relative", height: 300 }}>
  <Image src={url} alt="Cover" fill sizes="(max-width: 768px) 100vw, 50vw" style={{ objectFit: "cover" }} />
</div>
```

| Image rule | Detail |
|---|---|
| Size | Give `width` and `height`, or use `fill` with `sizes` |
| `alt` | Always meaningful (use `alt=""` for decorative images) |
| `priority` | Only for the main above-the-fold image |
| Remote images | Allow the host in `images.remotePatterns` in `next.config.ts` |
| Local images | Import them to get the size and blur placeholder automatically |

```tsx
// Fonts: loaded at build time with no layout shift and no runtime request
import { Inter } from "next/font/google";
import localFont from "next/font/local";

const inter = Inter({ subsets: ["latin"], display: "swap" });
const brand = localFont({ src: "./brand.woff2" });

<body className={inter.className}>...</body>
```

```tsx
// Third-party scripts
import Script from "next/script";

<Script src="https://example.com/widget.js" strategy="lazyOnload" />
```

| Script strategy | When it loads |
|---|---|
| `beforeInteractive` | Before the page becomes interactive (critical scripts) |
| `afterInteractive` | Soon after the page becomes interactive (default) |
| `lazyOnload` | When the browser is idle |

```tsx
// Load a heavy Client Component only when needed
import dynamic from "next/dynamic";

const Chart = dynamic(() => import("./Chart"), {
  loading: () => <p>Loading chart...</p>,
});
```

`ssr: false` can only be used inside a Client Component.

---

<a id="styling"></a>

## 🎨 Styling

| Option | Example |
|---|---|
| Global CSS | `import "./globals.css";` in the root layout |
| CSS Modules | `import styles from "./Card.module.css";` then `<div className={styles.card}>` |
| Tailwind CSS | Included in the `create-next-app` defaults |
| Sass | `npm install sass`, then use `.scss` files |
| Inline style | `<div style={{ color: "tomato" }}>` |
| CSS-in-JS | Works in Client Components: check each library's Next.js support |

---

<a id="env"></a>

## 🔐 Environment Variables

```bash
# .env.local  (never commit this file)
DATABASE_URL=postgres://user:password@host/db     # server only
NEXT_PUBLIC_SITE_NAME=My Site                     # also sent to the browser
```

```ts
const url = process.env.DATABASE_URL;                 // server code only
const name = process.env.NEXT_PUBLIC_SITE_NAME;       // available in the browser too
```

| File | Used for |
|---|---|
| `.env` | Defaults for all environments |
| `.env.local` | Local secrets, overrides `.env` (not committed) |
| `.env.development` | `next dev` only |
| `.env.production` | `next build` and `next start` |
| `.env.test` | Test runs |

| Rule | Detail |
|---|---|
| No prefix | Server only |
| `NEXT_PUBLIC_` prefix | **Public**: inlined into the browser bundle at build time |
| Secrets | Never use `NEXT_PUBLIC_` for keys or passwords |
| Changing values | Public variables are fixed at build time: rebuild after changing them |

---

<a id="errors"></a>

## 🚨 Errors, Loading & Not Found

```tsx
// app/error.tsx: must be a Client Component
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

```tsx
// app/not-found.tsx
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

| File | Catches |
|---|---|
| `error.tsx` | Errors while rendering a segment and its children |
| `global-error.tsx` | Errors in the root layout (must include `<html>` and `<body>`) |
| `not-found.tsx` | Missing pages and `notFound()` |
| `loading.tsx` | Not an error file: instant loading UI |

| Tip | Detail |
|---|---|
| Expected errors | Return them from Server Actions (for example `{ error: "..." }`) |
| Unexpected errors | Throw them and let `error.tsx` handle them |
| Production | Server error details are hidden from the browser: only a `digest` reference is shown |
| Event handlers | `error.tsx` does not catch errors in event handlers: use `try` and `catch` there |

---

<a id="config"></a>

## ⚙️ next.config.ts

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [{ protocol: "https", hostname: "images.example.com" }],
  },
  reactCompiler: true,          // automatic memoization (install babel-plugin-react-compiler)
  // cacheComponents: true,     // opt in to Cache Components

  async redirects() {
    return [{ source: "/old-page", destination: "/new-page", permanent: true }];
  },
  async rewrites() {
    return [{ source: "/api/:path*", destination: "https://api.example.com/:path*" }];
  },
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          { key: "X-Content-Type-Options", value: "nosniff" },
          { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
        ],
      },
    ];
  },
};

export default nextConfig;
```

| Option | Purpose |
|---|---|
| `images.remotePatterns` | Allow optimized images from external hosts |
| `reactCompiler` | Turn on the React Compiler |
| `cacheComponents` | Opt in to the Cache Components model |
| `output: "standalone"` | Minimal server output for Docker |
| `output: "export"` | Fully static export |
| `redirects`, `rewrites`, `headers` | Route-level rules |
| `basePath` | Serve the app under a sub-path |
| `poweredByHeader: false` | Remove the `X-Powered-By` header |

---

<a id="auth"></a>

## 🔑 Authentication & Authorization (pattern)

| Layer | What to do |
|---|---|
| Login | Verify credentials, then set a session in an `HttpOnly`, `Secure` cookie |
| Proxy | Redirect users with no session away from private routes (quick check only) |
| Data layer | Verify the session and the user's permissions **every time** data is read or changed |
| Server Actions and Route Handlers | Authorize inside each one: they are directly reachable |

```tsx
// A protected page: check on the server, then show the data
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

async function getUser() {
  const token = (await cookies()).get("session")?.value;
  if (!token) return null;
  return verifySession(token);          // your own function, or a library's helper
}

export default async function Dashboard() {
  const user = await getUser();
  if (!user) redirect("/login");
  return <h1>Welcome, {user.name}</h1>;
}
```

Popular libraries: Auth.js, Clerk, Supabase Auth and others. Use a maintained library instead of writing your own crypto.

---

<a id="typescript"></a>

## 🟦 TypeScript

| Type | From | For |
|---|---|---|
| `Metadata` | `next` | The `metadata` export and `generateMetadata` |
| `NextConfig` | `next` | `next.config.ts` |
| `MetadataRoute` | `next` | `sitemap.ts`, `robots.ts` and `manifest.ts` |
| `NextRequest`, `NextResponse` | `next/server` | Proxy and Route Handlers |
| `React.ReactNode` | `react` | The `children` prop |

```tsx
// Page props with async params
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

// Layout props
type LayoutProps = { children: React.ReactNode };
```

Newer versions also generate global type helpers such as `PageProps` and `LayoutProps` (run `next dev`, `next build` or `next typegen`): check the TypeScript docs for your version.

---

<a id="deploy"></a>

## 🚀 Deployment

| Option | How |
|---|---|
| **Vercel** | Push to Git and import the project: all features work |
| **Node.js server** | `npm run build`, then `npm run start` |
| **Docker** | Set `output: "standalone"`, build, then run `node .next/standalone/server.js` |
| **Static export** | Set `output: "export"`: plain files for any static host (no Server Actions, no per-request rendering) |
| **Other platforms** | Check the platform's Next.js support before choosing |

| Before you deploy | Check |
|---|---|
| Environment variables | Set on the host, and never commit `.env.local` |
| Build passes | `npm run build` with no errors |
| Linter | `npm run lint` |
| Production test | `npm run start` locally |
| Versions | Next.js and React are on a patched release |

---

<a id="testing"></a>

## 🧪 Testing

| Tool | Use |
|---|---|
| **Vitest or Jest** with React Testing Library | Unit tests for Client Components, hooks and plain functions |
| **Playwright or Cypress** | End-to-end tests for whole pages and flows |
| **ESLint** | Static checks (run through an npm script) |

Vitest and Jest do not support `async` Server Components well. Test those through **end-to-end tests**, and keep logic in plain functions that are easy to unit test.

```bash
npm init playwright@latest
npx playwright test
```

---

<a id="snippets"></a>

## 🧪 Ready-to-Copy Snippets

### Search box that updates the URL

```tsx
"use client";
import { usePathname, useRouter, useSearchParams } from "next/navigation";

export default function Search() {
  const searchParams = useSearchParams();
  const pathname = usePathname();
  const router = useRouter();

  function handleSearch(term: string) {
    const params = new URLSearchParams(searchParams.toString());
    if (term) params.set("q", term);
    else params.delete("q");
    router.replace(`${pathname}?${params.toString()}`);
  }

  return (
    <input
      aria-label="Search"
      defaultValue={searchParams.get("q") ?? ""}
      onChange={(event) => handleSearch(event.target.value)}
    />
  );
}
```

```tsx
// The page reads the same value on the server
export default async function Page({ searchParams }: { searchParams: Promise<{ q?: string }> }) {
  const { q = "" } = await searchParams;
  const results = await search(q);
  return <ResultList results={results} />;
}
```

Wrap a component that uses `useSearchParams` in `<Suspense>` on statically rendered pages, and debounce the typing in real projects.

### Form validation with Zod

```ts
"use server";
import { z } from "zod";

const schema = z.object({
  email: z.string().email("Enter a valid email."),
  message: z.string().min(10, "Write at least 10 characters."),
});

export async function sendMessage(previous: { error?: string }, formData: FormData) {
  const parsed = schema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) {
    return { error: parsed.error.issues[0]?.message ?? "Invalid input." };
  }
  await saveMessage(parsed.data);
  return {};
}
```

### Set a cookie from a Server Action (theme)

```ts
"use server";
import { cookies } from "next/headers";

export async function setTheme(theme: "light" | "dark") {
  (await cookies()).set("theme", theme, { path: "/", maxAge: 60 * 60 * 24 * 365 });
}
```

### Read the theme in the root layout

```tsx
import { cookies } from "next/headers";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const theme = (await cookies()).get("theme")?.value ?? "light";
  return (
    <html lang="en" data-theme={theme}>
      <body>{children}</body>
    </html>
  );
}
```

Reading `cookies()` in the root layout makes every page dynamic. Use it only if you need it.

### Optimistic update

```tsx
"use client";
import { useOptimistic } from "react";

export default function Todos({ todos, addTodo }: { todos: string[]; addTodo: (text: string) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic(todos, (current, text: string) => [...current, text]);

  async function action(formData: FormData) {
    const text = String(formData.get("text"));
    addOptimistic(text);          // show it immediately
    await addTodo(text);          // then save
  }

  return (
    <>
      <ul>{optimistic.map((t, i) => <li key={i}>{t}</li>)}</ul>
      <form action={action}><input name="text" /><button>Add</button></form>
    </>
  );
}
```

### Not found for a missing record

```tsx
import { notFound } from "next/navigation";

const product = await getProduct(id);
if (!product) notFound();
```

### Health check endpoint

```ts
// app/api/health/route.ts
export async function GET() {
  return Response.json({ status: "ok", time: new Date().toISOString() });
}
```

### Webhook endpoint (verify first)

```ts
// app/api/webhook/route.ts
export async function POST(request: Request) {
  const signature = request.headers.get("x-signature");
  const body = await request.text();               // raw body, needed for signature checks
  if (!isValidSignature(body, signature)) {        // your verification function
    return new Response("Invalid signature", { status: 401 });
  }
  // handle the event...
  return new Response("ok");
}
```

### Active link style

```tsx
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";

export function NavLink({ href, children }: { href: string; children: React.ReactNode }) {
  const pathname = usePathname();
  return (
    <Link href={href} aria-current={pathname === href ? "page" : undefined}>
      {children}
    </Link>
  );
}
```

### Delete with a bound Server Action

```tsx
import { deletePost } from "./actions";

function DeleteButton({ id }: { id: string }) {
  return (
    <form action={deletePost.bind(null, id)}>
      <button type="submit">Delete</button>
    </form>
  );
}
```

---

<a id="warnings"></a>

## 🐞 Common Errors & Warnings

*Messages are paraphrased: search for the key words in the docs.*

| Symptom | Usual cause and fix |
|---|---|
| A hook such as `useState` cannot be used in a Server Component | Add `"use client"` to that file, or move the interactive part into a small Client Component |
| `params` or `searchParams` should be awaited | They are Promises now: `const { slug } = await params;` |
| `cookies()` or `headers()` should be awaited | They are async: `const store = await cookies();` |
| Event handlers cannot be passed to Client Component props | A Server Component passed a function as a prop: move the handler into a Client Component |
| Hydration mismatch | Server and client HTML differ: avoid `Date.now()`, `Math.random()` and browser-only values in render, and check for invalid HTML nesting |
| `useSearchParams` needs a Suspense boundary | Wrap the component in `<Suspense>` |
| Dynamic server usage during build | A route that must be static used `cookies()`, `headers()` or `searchParams`: make it dynamic on purpose, or restructure |
| Image hostname is not configured | Add the host to `images.remotePatterns` in `next.config.ts` |
| Module not found for `fs` or `net` in the browser | Server-only code was imported into a Client Component: move it to the server or use `server-only` |
| Only async functions are allowed in a `use server` file | Do not export constants or types values from a `"use server"` file (types are fine): move them out |
| Functions cannot be passed directly to Client Components | Pass plain data, or use a Server Action |
| `window` or `document` is not defined | Browser code ran on the server: use it inside `useEffect`, or load the component with `dynamic` and `ssr: false` in a Client Component |
| A route conflicts: `page` and `route` in the same folder | A route cannot have both: separate the page and the API endpoint |
| `middleware.ts` is deprecated | Rename it to `proxy.ts` and export a function named `proxy` |
| Linter did not run during build | Since Next.js 16, run `npm run lint` yourself |
| Stale data after a change | Call `revalidatePath` or a tag function after the mutation |
| Environment variable is `undefined` in the browser | It needs the `NEXT_PUBLIC_` prefix, and the app must be rebuilt after changing it |

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Putting `"use client"` on every file | Keep components on the server by default, and add it only where needed |
| Using `useEffect` to fetch data in a page | Fetch in a Server Component |
| Forgetting to `await` `params`, `cookies()` or `headers()` | They are async |
| Fetching one request after another | Use `Promise.all` for independent requests |
| Not handling loading and errors | Add `loading.tsx`, `error.tsx` and `not-found.tsx` |
| Checking permissions only in the proxy | Authorize in the data layer, Server Actions and Route Handlers too |
| Trusting Server Action inputs | Validate and authorize every call |
| Secrets in `NEXT_PUBLIC_` variables | Keep secrets server-side only |
| Using `next/router` in the App Router | Use `next/navigation` |
| Using `<a>` for internal links | Use `<Link>` |
| Using `<img>` for big images | Use `next/image` |
| Calling `redirect()` inside a `try` and `catch` | Call it outside, since it works by throwing |
| Reading `cookies()` in the root layout without need | It makes every page dynamic |
| Assuming `fetch` is cached | Since Next.js 15 it is not cached by default: opt in deliberately |
| Passing functions or class instances from Server to Client | Pass plain, serializable data |
| Putting database code in a file a Client Component imports | Use `server-only` to protect it |
| Using in-memory storage in production | Use a database: memory resets and is not shared across instances |
| Skipping upgrades | Keep Next.js and React on patched versions |
| Starting a new project on the Pages Router | Use the App Router |

---

## 💡 Quick Reminders

- Server Components by default, `"use client"` only for interactivity
- `params`, `searchParams`, `cookies()` and `headers()` are async: always `await` them
- Fetch data on the server, and start independent requests in parallel
- Validate and authorize inside every Server Action and Route Handler
- Revalidate after mutations with `revalidatePath` or a tag
- Use `<Link>`, `next/image` and `next/font`
- Add `loading.tsx`, `error.tsx` and `not-found.tsx`
- `NEXT_PUBLIC_` means public
- `proxy.ts` replaces `middleware.ts` in Next.js 16
- Keep Next.js and React up to date, and read the docs for your exact version