# ⚡ TypeScript Cheat Sheet

<p align="center">
  <a href="https://github.com/PrashUpdates/techstack-handbook/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./notes.md"><img src="https://img.shields.io/badge/Notes-3FB950?style=for-the-badge" alt="Notes" /></a>
</p>

> A quick reference for TypeScript: types, interfaces, generics, narrowing, utility types, classes, configuration, async code and ready-to-copy patterns.

**Jump to:**
[Setup](#setup) · [Basic Types](#basic) · [Inference](#inference) · [any, unknown, never](#special) · [Arrays & Tuples](#arrays) · [Objects](#objects) · [Union & Intersection](#unions) · [Literal Types](#literals) · [Type vs Interface](#type-interface) · [Functions](#functions) · [Generics](#generics) · [Narrowing](#narrowing) · [Discriminated Unions](#discriminated) · [Utility Types](#utility) · [keyof & typeof](#keyof) · [Advanced Types](#advanced) · [Assertions](#assertions) · [Enums](#enums) · [Classes](#classes) · [Modules](#modules) · [Declarations](#declarations) · [DOM](#dom) · [Async](#async) · [Errors](#errors) · [tsconfig](#tsconfig) · [Snippets](#snippets) · [Compiler Errors](#compiler-errors) · [Mistakes](#mistakes)

---

<a id="setup"></a>

## 🧱 Setup & Commands

| Task | Command |
|---|---|
| Install TypeScript in a project | `npm install --save-dev typescript` |
| Install Node.js types | `npm install --save-dev @types/node` |
| Create `tsconfig.json` | `npx tsc --init` |
| Compile the project | `npx tsc` |
| Compile and watch for changes | `npx tsc --watch` |
| Type check only (no output files) | `npx tsc --noEmit` |
| Compile one file | `npx tsc file.ts` |
| Check the version | `npx tsc --version` |
| Run a file directly during development | `npx tsx src/index.ts` |
| Start a Vite project with TypeScript | `npm create vite@latest my-app -- --template vanilla-ts` |

| File type | Purpose |
|---|---|
| `.ts` | TypeScript code |
| `.tsx` | TypeScript with JSX (React) |
| `.d.ts` | Declaration file: types only, no code |
| `tsconfig.json` | Compiler settings for the project |

**Remember:** types exist only while you write and build. The compiler removes them and outputs plain JavaScript.

---

<a id="basic"></a>

## 🔤 Basic Types

| Type | Example | Notes |
|---|---|---|
| `string` | `"hello"` | Text |
| `number` | `42`, `3.14` | Integers and decimals |
| `boolean` | `true` | |
| `bigint` | `100n` | Very large integers |
| `symbol` | `Symbol("id")` | Unique value |
| `null` | `null` | Its own type under `strict` |
| `undefined` | `undefined` | Its own type under `strict` |
| `object` | `{}` | Any non-primitive |
| `void` | no return value | For functions that return nothing |
| `any` | anything | Turns checking off: avoid |
| `unknown` | anything | Safe: must be checked before use |
| `never` | no value | Impossible cases, functions that never return |

```ts
const name: string = "Ada";
const age: number = 36;
const isAdmin: boolean = false;
let value: string | number;    // union: one of several types
```

---

<a id="inference"></a>

## 🧠 Type Inference

TypeScript works out most types for you.

```ts
let city = "Paris";             // string
const count = 3;                // the literal type 3
const prices = [9.99, 4.5];     // number[]
const user = { name: "Ada" };   // { name: string }

function double(n: number) {    // return type inferred as number
  return n * 2;
}
```

| Annotate | Let inference handle |
|---|---|
| Function parameters | Local variables with an obvious value |
| Exported function return types | Return types of small private helpers |
| Empty starting values, such as `[]` | Array and object literals |
| Variables declared without a value | Loop variables |

```ts
const items: string[] = [];      // without the annotation this would be never[]
let result: number;              // declared now, assigned later
```

---

<a id="special"></a>

## 🚫 any, unknown, never

| Type | Meaning | Safe? |
|---|---|---|
| `any` | Opt out of type checking | No |
| `unknown` | A value of a type you do not know yet | Yes, must be narrowed first |
| `never` | A value that can never occur | Yes |

```ts
function handle(value: unknown) {
  if (typeof value === "string") {
    return value.toUpperCase();   // narrowed to string
  }
  // value.toUpperCase();         // Error: value is still unknown
}

function fail(message: string): never {
  throw new Error(message);       // never returns
}
```

**Rule:** use `unknown` instead of `any` for data you do not control.

---

<a id="arrays"></a>

## 📚 Arrays & Tuples

```ts
const names: string[] = ["Ada", "Grace"];
const scores: Array<number> = [90, 85];            // same thing
const frozen: readonly string[] = ["a", "b"];      // cannot be changed
const matrix: number[][] = [[1, 2], [3, 4]];

// Tuple: fixed length, each position has its own type
const entry: [string, number] = ["Ada", 36];
const optional: [string, number?] = ["Ada"];
const named: [name: string, age: number] = ["Ada", 36];
const [first, second] = entry;                     // destructuring keeps the types
```

| Task | Type |
|---|---|
| Array of strings | `string[]` |
| Read-only array | `readonly string[]` |
| Array of mixed values | `(string \| number)[]` |
| Tuple with rest items | `[string, ...number[]]` |

---

<a id="objects"></a>

## 🗂️ Objects

```ts
const user: { name: string; age: number; email?: string } = {
  name: "Ada",
  age: 36,
};

type User = {
  readonly id: number;       // cannot be reassigned
  name: string;
  email?: string;            // optional
  [key: string]: unknown;    // index signature: extra keys allowed
};
```

| Modifier | Meaning | Example |
|---|---|---|
| `?` | Optional property | `email?: string` |
| `readonly` | Cannot be reassigned | `readonly id: number` |
| Index signature | Any number of keys of one type | `[key: string]: number` |
| Nested object | Object inside an object | `address: { city: string }` |

```ts
// Record: a clean way to write a dictionary
const scores: Record<string, number> = { ada: 10, grace: 12 };

// Extra properties: allowed on variables, rejected on fresh object literals
type Point = { x: number; y: number };
const p = { x: 1, y: 2, label: "A" };
const point: Point = p;                  // OK
// const q: Point = { x: 1, y: 2, label: "A" };   // Error: unknown property in a literal
```

---

<a id="unions"></a>

## 🔀 Union & Intersection Types

```ts
// Union: one of several types
type Id = string | number;
let userId: Id = 42;
userId = "abc-123";

// Intersection: all of them combined
type Named = { name: string };
type Aged = { age: number };
type Person = Named & Aged;        // needs both name and age

// Union with null
let email: string | null = null;
```

| Operator | Name | Meaning |
|---|---|---|
| Pipe symbol between types | Union | Either type |
| `&` | Intersection | Both types together |

---

<a id="literals"></a>

## 🎯 Literal Types & `as const`

```ts
type Direction = "up" | "down" | "left" | "right";
type Status = "idle" | "loading" | "success" | "error";
type Dice = 1 | 2 | 3 | 4 | 5 | 6;

let move: Direction = "up";
// move = "north";                 // Error

// as const: makes a value read-only and keeps the exact literal types
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number];            // "admin" or "editor" or "viewer"

const COLORS = { primary: "#0969da", danger: "#cf222e" } as const;
type ColorName = keyof typeof COLORS;          // "primary" or "danger"
```

---

<a id="type-interface"></a>

## ⚖️ `type` vs `interface`

```ts
type User = { id: number; name: string };

interface Product {
  id: number;
  title: string;
}

// Extending
interface Book extends Product { author: string }
type Admin = User & { permissions: string[] };
```

| | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Extend | `extends` | `&` intersection |
| Declaration merging | Yes | No |
| Unions and tuples | No | Yes |
| Primitives and aliases | No | Yes |
| Mapped and conditional types | No | Yes |
| Class `implements` | Yes | Yes (for object types) |

**Rule of thumb:** use `interface` for object shapes and class contracts, `type` for everything else. Pick one style per team and stay consistent.

---

<a id="functions"></a>

## 🧩 Functions

```ts
// Parameters and return type
function add(a: number, b: number): number {
  return a + b;
}

// Arrow function
const greet = (name: string): string => `Hello, ${name}!`;

// Optional, default and rest parameters
function createUser(name: string, age?: number, role = "member") {}
function sum(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}

// Function type
type Operation = (a: number, b: number) => number;
const subtract: Operation = (a, b) => a - b;

// Callback parameter
function repeat(times: number, action: (index: number) => void) {
  for (let i = 0; i < times; i++) action(i);
}

// Returns nothing
function log(message: string): void {
  console.log(message);
}

// Overloads: different ways to call one function
function format(value: string): string;
function format(value: number): string;
function format(value: string | number): string {
  return String(value);
}

// Typed this
function click(this: HTMLElement) {
  this.classList.add("active");
}

// Destructured parameter
function show({ name, role = "guest" }: { name: string; role?: string }) {
  return `${name} (${role})`;
}
```

| Type | Meaning |
|---|---|
| `void` | The function returns nothing useful |
| `never` | The function never returns (throws or loops forever) |
| `(a: number) => string` | A function type |
| `Function` | Avoid: too loose |

---

<a id="generics"></a>

## 🧬 Generics

Generics are type variables: one piece of code that works with many types.

```ts
// Generic function
function firstItem<T>(items: T[]): T | undefined {
  return items[0];
}
const n = firstItem([1, 2, 3]);       // number or undefined
const s = firstItem(["a", "b"]);      // string or undefined

// Constraint: T must have a length
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

// Generic interface and type
interface ApiResponse<T> {
  data: T;
  error?: string;
}
type Pair<A, B> = [A, B];

// Default type parameter
interface Box<T = string> {
  value: T;
}

// Generic class
class Stack<T> {
  private items: T[] = [];
  push(item: T) { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}

// Explicit type argument
const numbers = new Stack<number>();
```

| Convention | Use |
|---|---|
| `T` | A general type |
| `K` | A key type |
| `V` | A value type |
| `TItem`, `TData` | A more descriptive name |

---

<a id="narrowing"></a>

## 🔎 Type Narrowing

| Technique | Example | Narrows to |
|---|---|---|
| `typeof` | `typeof x === "string"` | A primitive type |
| `instanceof` | `x instanceof Date` | A class type |
| `in` | `"swim" in animal` | The type that has that property |
| Equality | `x !== null` | Removes `null` |
| Truthiness | `if (name)` | Removes `null`, `undefined`, empty text |
| `Array.isArray` | `Array.isArray(x)` | An array type |
| Discriminant | `shape.kind === "circle"` | One member of a union |
| Custom guard | `isUser(x)` | A type you define |

```ts
// Custom type guard
interface Cat { meow: () => void }
interface Dog { bark: () => void }

function isCat(pet: Cat | Dog): pet is Cat {
  return "meow" in pet;
}

function speak(pet: Cat | Dog) {
  if (isCat(pet)) pet.meow();      // Cat
  else pet.bark();                 // Dog
}

// Assertion function: throws if the check fails
function assertString(value: unknown): asserts value is string {
  if (typeof value !== "string") throw new Error("Expected a string");
}

// Optional chaining and nullish coalescing keep types accurate
const city = user?.address?.city ?? "Unknown";
```

---

<a id="discriminated"></a>

## 🏷️ Discriminated Unions

Give each member a shared property with a unique literal value.

```ts
type RequestState =
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function render(state: RequestState): string {
  switch (state.status) {
    case "loading":
      return "Loading...";
    case "success":
      return `Loaded ${state.data.length} items`;   // data is available here
    case "error":
      return `Error: ${state.message}`;             // message is available here
    default: {
      // Exhaustive check: adding a new status later shows an error here
      const unreachable: never = state;
      return unreachable;
    }
  }
}

// A reusable result type
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: string };
```

---

<a id="utility"></a>

## 🛠️ Utility Types

| Utility | What it does |
|---|---|
| `Partial<T>` | Makes all properties optional |
| `Required<T>` | Makes all properties required |
| `Readonly<T>` | Makes all properties read-only |
| `Pick<T, K>` | Keeps only the chosen properties |
| `Omit<T, K>` | Removes the chosen properties |
| `Record<K, V>` | Object with keys K and values V |
| `Exclude<T, U>` | Removes types from a union |
| `Extract<T, U>` | Keeps only matching types from a union |
| `NonNullable<T>` | Removes `null` and `undefined` |
| `ReturnType<F>` | The return type of a function |
| `Parameters<F>` | The parameters of a function, as a tuple |
| `Awaited<T>` | The type a Promise resolves to |
| `InstanceType<C>` | The instance type of a class |
| `ConstructorParameters<C>` | The constructor parameters of a class |
| `Uppercase<S>` / `Lowercase<S>` | Change the case of a string literal type |
| `Capitalize<S>` / `Uncapitalize<S>` | Change the first letter of a string literal type |

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type PublicUser = Omit<User, "password">;
type UserSummary = Pick<User, "id" | "name">;
type UserUpdate = Partial<Omit<User, "id">>;
type UserMap = Record<number, User>;

type NoNull = NonNullable<string | null | undefined>;        // string
type Remaining = Exclude<"a" | "b" | "c", "a">;              // "b" or "c"
type Result = ReturnType<typeof fetchUser>;
type Resolved = Awaited<ReturnType<typeof fetchUser>>;
```

---

<a id="keyof"></a>

## 🔑 keyof, typeof & Indexed Access

```ts
const settings = { theme: "dark", fontSize: 14 };

type Settings = typeof settings;            // { theme: string; fontSize: number }
type SettingKey = keyof Settings;           // "theme" or "fontSize"
type FontSize = Settings["fontSize"];       // number
type Values = Settings[keyof Settings];     // string or number

// Type of an array item
const list = ["a", "b"] as const;
type Item = (typeof list)[number];          // "a" or "b"

// Type-safe property getter
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
getProp(settings, "theme");                 // string
// getProp(settings, "color");              // Error
```

---

<a id="advanced"></a>

## 🧪 Advanced Types

```ts
// Mapped type: transform every property
type Optional<T> = { [K in keyof T]?: T[K] };
type Flags<T> = { [K in keyof T]: boolean };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };   // remove readonly

// Conditional type
type IsString<T> = T extends string ? "yes" : "no";
type A = IsString<string>;     // "yes"

// infer: pull a type out of another
type ElementType<T> = T extends (infer U)[] ? U : T;
type Item = ElementType<string[]>;     // string

type Unwrap<T> = T extends Promise<infer U> ? U : T;

// Template literal types
type EventName = `on${Capitalize<"click" | "hover">}`;   // "onClick" or "onHover"
type Route = `/${string}`;

// Branded type: stops mixing up values that share the same base type
type UserId = number & { readonly __brand: "UserId" };
type OrderId = number & { readonly __brand: "OrderId" };

// Recursive type
type Json = string | number | boolean | null | Json[] | { [key: string]: Json };
```

---

<a id="assertions"></a>

## 📌 Assertions & `satisfies`

```ts
// Assertion: you tell the compiler you know better (nothing is converted)
const input = document.querySelector("#email") as HTMLInputElement;

// Non-null assertion: you promise it is not null (use sparingly)
const title = document.getElementById("title")!;

// satisfies: check against a type but keep the precise inferred type
type Theme = Record<string, string>;
const theme = {
  primary: "#0969da",
  danger: "#cf222e",
} satisfies Theme;

theme.primary.toUpperCase();    // still known to be a string

// Double assertion (last resort)
const value = someValue as unknown as TargetType;
```

| Tool | Does it check at runtime? | Use when |
|---|---|---|
| `as Type` | No | You really know more than the compiler |
| `!` | No | You are sure a value is not null |
| `satisfies` | No, but checks at compile time | You want validation without widening |
| Type guard | Yes | You want a real runtime check |

**Warning:** assertions can hide bugs. Prefer narrowing and type guards.

---

<a id="enums"></a>

## 🔢 Enums

```ts
// String enum
enum Role {
  Admin = "ADMIN",
  User = "USER",
}
let role: Role = Role.Admin;

// Numeric enum
enum Level { Low, Medium, High }       // 0, 1, 2

// const enum: inlined at compile time
const enum Direction { Up, Down }
```

| Option | Generates JavaScript? | Notes |
|---|---|---|
| `enum` | Yes | A real object at runtime |
| Literal union | No | Simplest, usually preferred |
| `as const` object | A plain object | Gives you values and a derived type |

```ts
// Preferred alternative: a const object plus a derived type
const Status = { Active: "active", Inactive: "inactive" } as const;
type Status = (typeof Status)[keyof typeof Status];    // "active" or "inactive"
```

---

<a id="classes"></a>

## 🏛️ Classes

```ts
class Account {
  readonly id: number;               // set once
  private balance = 0;               // class only
  protected owner: string;           // class and subclasses
  static count = 0;                  // belongs to the class
  #secret = "x";                     // JavaScript private field

  constructor(id: number, owner: string) {
    this.id = id;
    this.owner = owner;
    Account.count++;
  }

  deposit(amount: number): void {
    this.balance += amount;
  }

  get total(): number {
    return this.balance;
  }
}

// Parameter properties: declare and assign in one step
class Person {
  constructor(public name: string, private age: number) {}
}

// Implementing an interface
interface Printable {
  print(): void;
}
class Report implements Printable {
  print() { console.log("Printing..."); }
}

// Inheritance and abstract classes
abstract class Shape {
  abstract area(): number;
  describe() { return `Area: ${this.area()}`; }
}
class Circle extends Shape {
  constructor(private radius: number) { super(); }
  area() { return Math.PI * this.radius ** 2; }
}

// Generic class
class Box<T> {
  constructor(public value: T) {}
}
```

| Modifier | Visible from |
|---|---|
| `public` (default) | Everywhere |
| `protected` | The class and its subclasses |
| `private` | The class only (checked by TypeScript) |
| `#field` | The class only (enforced at runtime) |
| `readonly` | Assigned once, then read-only |
| `static` | The class itself, not instances |
| `abstract` | Must be implemented by subclasses |

---

<a id="modules"></a>

## 📦 Modules

```ts
// types.ts
export interface User { id: number; name: string }
export type Role = "admin" | "user";
export const DEFAULT_ROLE: Role = "user";
export default function greet(user: User) { return `Hi ${user.name}`; }

// main.ts
import greet, { DEFAULT_ROLE } from "./types";
import type { User, Role } from "./types";     // type-only import, erased at build
import { type Role as UserRole } from "./types"; // inline type import
import * as types from "./types";

export type { User };                          // type-only export
```

| Rule | Detail |
|---|---|
| `import type` | For imports that are only types: clearer and removed from the output |
| `export type` | Re-export a type without any runtime code |
| Extensions | With `module` set to `NodeNext`, relative imports need the `.js` extension in the import path |
| Path aliases | Use `paths` and `baseUrl` in `tsconfig.json` (and tell your bundler too) |

---

<a id="declarations"></a>

## 📄 Declaration Files & `@types`

| Case | What to do |
|---|---|
| The library ships its own types | Nothing: it works automatically |
| Types come from DefinitelyTyped | `npm install --save-dev @types/package-name` |
| No types exist | Add `declare module "name";` in a `.d.ts` file, or write the types |
| Node.js globals | Install `@types/node` |
| Browser globals | Include `"lib": ["DOM"]` in `tsconfig.json` |

```ts
// global.d.ts
declare module "untyped-library";

declare module "*.svg" {
  const src: string;
  export default src;
}

declare global {
  interface Window {
    appVersion: string;
  }
}
export {};   // makes this file a module so declare global works

declare const API_URL: string;     // a global value provided elsewhere
```

---

<a id="dom"></a>

## 🌐 DOM

```ts
// querySelector returns Element or null: check first
const button = document.querySelector("#save");
if (button) {
  button.addEventListener("click", () => console.log("Saved"));
}

// Generic argument for a specific element type
const input = document.querySelector<HTMLInputElement>("#email");
if (input) console.log(input.value);

// Typed events
function handleInput(event: Event) {
  const target = event.target as HTMLInputElement;
  console.log(target.value);
}

const form = document.querySelector<HTMLFormElement>("#form");
form?.addEventListener("submit", (event: SubmitEvent) => {
  event.preventDefault();
  const data = Object.fromEntries(new FormData(form));
  console.log(data);
});

// Keyboard and mouse events
document.addEventListener("keydown", (e: KeyboardEvent) => {
  if (e.key === "Escape") console.log("closed");
});
button?.addEventListener("click", (e: MouseEvent) => console.log(e.clientX));

// Create elements
const item = document.createElement("li");
item.textContent = "New item";
```

| Common element type | For |
|---|---|
| `HTMLElement` | Any element |
| `HTMLInputElement` | `input` |
| `HTMLButtonElement` | `button` |
| `HTMLFormElement` | `form` |
| `HTMLTextAreaElement` | `textarea` |
| `HTMLSelectElement` | `select` |
| `HTMLImageElement` | `img` |
| `HTMLCanvasElement` | `canvas` |

---

<a id="async"></a>

## ⏳ Async Code

```ts
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}

// An async function returns a Promise of its result type
async function loadTodo(id: number): Promise<Todo> {
  const response = await fetch(`/api/todos/${id}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);

  const data: unknown = await response.json();   // json() returns any, so use unknown
  if (!isTodo(data)) throw new Error("Unexpected data shape");
  return data;
}

function isTodo(value: unknown): value is Todo {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "title" in value
  );
}

// Run in parallel
const [users, posts] = await Promise.all([loadUsers(), loadPosts()]);

// Promise constructor with a type
const wait = (ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms));

// Awaited and ReturnType
type Loaded = Awaited<ReturnType<typeof loadTodo>>;    // Todo
```

**Tip:** never trust data from outside your program. Validate it with a type guard or a schema library such as Zod.

---

<a id="errors"></a>

## 🚨 Error Handling

```ts
try {
  riskyOperation();
} catch (error) {                       // error is unknown under strict
  if (error instanceof Error) {
    console.error(error.message);
  } else {
    console.error("Unknown error", error);
  }
}

// Custom error class
class ApiError extends Error {
  constructor(message: string, public status: number) {
    super(message);
    this.name = "ApiError";
  }
}

// Result type instead of throwing
type Result<T> = { ok: true; value: T } | { ok: false; error: string };
```

---

<a id="tsconfig"></a>

## ⚙️ tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src"]
}
```

| Option | Purpose |
|---|---|
| `strict` | Turns on all strict checks (**always enable**) |
| `target` | Which JavaScript version to output |
| `module` | Module system of the output |
| `moduleResolution` | How imports are found (`NodeNext` or `Bundler`) |
| `lib` | Built-in types to include (add `DOM` for browsers) |
| `outDir` / `rootDir` | Output folder and source folder |
| `include` / `exclude` | Which files belong to the project |
| `noEmit` | Only type check, write no files |
| `noUncheckedIndexedAccess` | Lookups may be `undefined`: safer |
| `skipLibCheck` | Skip checking dependency `.d.ts` files (faster) |
| `esModuleInterop` | Smoother imports from CommonJS packages |
| `resolveJsonModule` | Allow importing `.json` files |
| `sourceMap` | Debug the original TypeScript |
| `jsx` | How `.tsx` is compiled, such as `react-jsx` |
| `isolatedModules` | Each file can be compiled on its own (needed by many bundlers) |
| `verbatimModuleSyntax` | Keeps import and export type handling explicit |
| `declaration` | Generate `.d.ts` files (for libraries) |
| `incremental` | Faster repeated builds |
| `paths` and `baseUrl` | Import aliases such as `@/components` |

### What `strict` turns on

| Check | Effect |
|---|---|
| `strictNullChecks` | `null` and `undefined` are separate types |
| `noImplicitAny` | Every value needs a known type |
| `strictFunctionTypes` | Stricter checking of function parameters |
| `strictPropertyInitialization` | Class properties must be set in the constructor |
| `useUnknownInCatchVariables` | Catch variables are `unknown` |
| `noImplicitThis` | `this` must have a known type |
| `alwaysStrict` | Emits strict mode code |

---

<a id="snippets"></a>

## 🧪 Ready-to-Copy Snippets

### Typed `fetch` helper

```ts
async function fetchJson<T>(url: string, init?: RequestInit): Promise<T> {
  const response = await fetch(url, init);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return (await response.json()) as T;    // validate the data if you do not control the API
}

const user = await fetchJson<{ id: number; name: string }>("/api/user");
```

### Typed `debounce`

```ts
function debounce<A extends unknown[]>(fn: (...args: A) => void, delay = 300) {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: A) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

### Typed `groupBy`

```ts
function groupBy<T, K extends string>(
  items: T[],
  getKey: (item: T) => K
): Partial<Record<K, T[]>> {
  const groups: Partial<Record<K, T[]>> = {};
  for (const item of items) {
    (groups[getKey(item)] ??= []).push(item);
  }
  return groups;
}
```

### Typed `localStorage` helper

```ts
function loadFromStorage<T>(key: string, fallback: T): T {
  try {
    const raw = localStorage.getItem(key);
    return raw ? (JSON.parse(raw) as T) : fallback;
  } catch {
    return fallback;
  }
}
```

### Exhaustive switch helper

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}
```

### Typed event emitter

```ts
type Events = { login: { user: string }; logout: undefined };

class Emitter<E extends Record<string, unknown>> {
  private handlers: { [K in keyof E]?: ((payload: E[K]) => void)[] } = {};

  on<K extends keyof E>(event: K, handler: (payload: E[K]) => void) {
    (this.handlers[event] ??= []).push(handler);
  }

  emit<K extends keyof E>(event: K, payload: E[K]) {
    this.handlers[event]?.forEach((handler) => handler(payload));
  }
}

const bus = new Emitter<Events>();
bus.on("login", ({ user }) => console.log(user));
bus.emit("login", { user: "Ada" });
```

### Check that an array item exists (with `noUncheckedIndexedAccess`)

```ts
const items = ["a", "b"];
const first = items[0];          // string or undefined
if (first !== undefined) {
  console.log(first.toUpperCase());
}
```

### Object keys with proper types

```ts
const keys = Object.keys(settings) as (keyof typeof settings)[];
for (const key of keys) {
  console.log(settings[key]);
}
```

### React: typed props and state

```tsx
import { useState } from "react";

type ButtonProps = {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
};

function Button({ label, onClick, variant = "primary" }: ButtonProps) {
  return <button className={variant} onClick={onClick}>{label}</button>;
}

function Counter() {
  const [count, setCount] = useState<number>(0);
  const [user, setUser] = useState<{ name: string } | null>(null);
  return <Button label={`Clicked ${count}`} onClick={() => setCount(count + 1)} />;
}
```

---

<a id="compiler-errors"></a>

## 🐞 Common Compiler Errors

| Code | Message | Usual cause and fix |
|---|---|---|
| `TS2322` | Type X is not assignable to type Y | Wrong value for a typed variable or property: fix the value or the type |
| `TS2345` | Argument of type X is not assignable to parameter of type Y | Passing the wrong type to a function: convert or narrow it |
| `TS2339` | Property does not exist on type | Typo, or the type is too wide: narrow it or add the property to the type |
| `TS7006` | Parameter implicitly has an `any` type | Add a type annotation to the parameter |
| `TS7053` | Element implicitly has an `any` type because the type has no index signature | Use a `Record`, an index signature or `keyof` |
| `TS2304` | Cannot find name | Missing import, missing type package or missing `lib` setting |
| `TS2307` | Cannot find module | Wrong path, or missing package or `@types` package |
| `TS18047` / `TS2531` | Value is possibly null | Check for `null` first, or use `?.` |
| `TS18048` / `TS2532` | Value is possibly undefined | Check for `undefined`, or use `??` |
| `TS2564` | Property has no initializer | Set it in the constructor, make it optional, or use `!` if you are sure |
| `TS2540` | Cannot assign to a read-only property | Remove `readonly` or create a new object |
| `TS2741` | Property is missing in the type | Add the missing property |
| `TS2367` | This comparison appears to be unintentional | The two types never overlap: check the logic |
| `TS2769` | No overload matches this call | Check each argument against the overloads |
| `TS1259` / `TS1192` | Module can only be default-imported with `esModuleInterop` | Enable `esModuleInterop` |
| `TS2688` | Cannot find type definition file | Install the `@types` package or fix `types` in `tsconfig.json` |

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Using `any` to silence an error | Use `unknown` and narrow it, or fix the type |
| Leaving `strict` off | Enable `"strict": true` |
| Trusting `as` on outside data | Validate with a type guard or schema library |
| Assuming types exist at runtime | Types are erased: use a runtime check for real data |
| `response.json()` is `any` | Assign it to `unknown` and validate |
| Using `!` everywhere | Check for `null` instead |
| Using `// @ts-ignore` | Prefer `// @ts-expect-error` with a short reason |
| `String`, `Number`, `Boolean` as types | Use lowercase `string`, `number`, `boolean` |
| Using `object` or `Function` as types | Describe the real shape or signature |
| Annotating everything | Let inference do the easy work |
| `enum` for simple cases | A literal union or `as const` object is lighter |
| Mutating a `readonly` array | Make a copy with spread |
| Forgetting `import type` for type-only imports | Use `import type` |
| `Object.keys` returns `string[]` | Cast to `(keyof T)[]` only when you know the object has no extra keys |
| Forgetting `await` | The value is a `Promise`, not the result |
| `catch` variable treated as `Error` | It is `unknown`: check with `instanceof Error` |
| Class property never set | Initialize it, mark it optional, or set it in the constructor |
| Editor shows errors but the build works (or the other way around) | Make sure the editor uses the workspace TypeScript version and the right `tsconfig.json` |
| Missing types for a library | Install `@types/library-name` |
| Storing secrets in front-end code | Never do this: types do not protect secrets |

---

## 💡 Quick Reminders

- Always enable `"strict": true`
- Types disappear at runtime, so validate outside data
- Prefer `unknown` over `any`
- Prefer literal unions and discriminated unions over enums and loose strings
- Let inference work, and annotate function parameters and exported return types
- Use `import type` for type-only imports
- Use `satisfies` to validate without losing precise types
- Use `tsc --noEmit` to check types in scripts and CI
- Read the first compiler error first: later errors are often caused by it