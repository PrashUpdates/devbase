# 📝 TypeScript Notes

<p align="center">
  <a href="https://github.com/PrashUpdates/techstack-handbook/blob/main/README.md#frontend"><img src="https://img.shields.io/badge/Back%20to%20main-6E7681?style=for-the-badge" alt="Back to main" /></a>
  <a href="./docs.md"><img src="https://img.shields.io/badge/Docs-2F81F7?style=for-the-badge" alt="Docs" /></a>
  <a href="./cheat-sheet.md"><img src="https://img.shields.io/badge/Cheat%20Sheet-F38020?style=for-the-badge" alt="Cheat Sheet" /></a>
</p>

> Study notes, mental models, common mistakes, practice exercises and mini projects to use alongside the TypeScript docs.

**Jump to:**
[Key Takeaways](#takeaways) · [Mental Models](#models) · [Common Mistakes](#mistakes) · [Quick Tips](#tips) · [Roadmap](#roadmap) · [Exercises](#exercises) · [Mini Projects](#projects) · [Self-Check](#selfcheck) · [Glossary](#glossary) · [FAQ](#faq)

---

<a id="takeaways"></a>

## 🧠 Key Takeaways

- TypeScript is **JavaScript with types**: every valid JavaScript program is also valid TypeScript
- Types are checked **before** your code runs, so many bugs are caught while you type
- Types are **erased** when the code is compiled, so they do not exist at runtime
- Because types vanish, data from outside your program (APIs, forms, files) must still be **validated**
- Always enable `"strict": true`
- Let **inference** do the easy work, and annotate function parameters and exported return types
- Prefer `unknown` over `any`, and narrow it before use
- TypeScript compares types by **shape** (structural typing), not by name
- Use **literal unions** (`"idle" or "loading"`) and **discriminated unions** to model states
- Use **generics** when one piece of code must work with many types
- Use **utility types** (`Partial`, `Pick`, `Omit`, `Record`) instead of rewriting types by hand
- Use `import type` for imports that are only types
- Avoid type assertions (`as`) and the non-null assertion (`!`) unless you are certain
- Read the **first** compiler error first: later errors are often caused by it

---

<a id="models"></a>

## 🧭 Mental Models

### 1. Types are a safety net that is removed at runtime

TypeScript checks your code while you write it, then **removes all types** and outputs plain JavaScript.

```
app.ts  →  type check  →  remove types  →  app.js  →  runs in the browser or Node.js
```

| Time | What exists |
|---|---|
| Compile time (while writing and building) | Types, interfaces, annotations, generics |
| Runtime (while the program runs) | Only JavaScript values: no types |

This is why this code is a type error but not a runtime safety check:

```ts
const data = JSON.parse(input) as User;   // you told the compiler it is a User
// If input is not really a User, TypeScript cannot know. The bug appears at runtime.
```

### 2. A type is a set of allowed values

Think of a type as a club with entry rules. `string` accepts all text. The literal type `"up"` accepts exactly one value. A union is a bigger club, and an intersection is a stricter one.

| Type | Allowed values |
|---|---|
| `string` | Any text |
| `"up"` | Only the text `"up"` |
| `"up"` or `"down"` (a union) | Either of those two |
| `number` and `string` together (an intersection) | Nothing: `never` |
| `unknown` | Everything, but you cannot use it until you check it |
| `never` | Nothing |

### 3. Structural typing: shape matters, not name

If a value has the right properties, it fits the type, whatever it is called.

```ts
interface Point { x: number; y: number }

function print(point: Point) {
  console.log(point.x, point.y);
}

const spot = { x: 10, y: 20, label: "Home" };
print(spot);   // OK: it has x and y
```

### 4. Narrowing: types flow through your code

Each check you write makes TypeScript's knowledge more precise inside that block.

```ts
function format(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();   // here, value is a string
  }
  return value.toFixed(2);        // here, value is a number
}
```

Useful checks: `typeof`, `instanceof`, `in`, equality, truthiness, `Array.isArray`, a shared literal property, or a custom type guard.

### 5. Generics are function parameters, but for types

A function takes values as parameters. A generic takes **types** as parameters.

```ts
function firstItem<T>(items: T[]): T | undefined {
  return items[0];
}

firstItem([1, 2, 3]);       // T becomes number
firstItem(["a", "b"]);      // T becomes string
```

### 6. Make impossible states impossible

Model your data so invalid combinations cannot be written. A discriminated union is the best tool for this.

```ts
// Weak: allows nonsense like loading with an error and data at once
type Weak = { loading: boolean; data?: string[]; error?: string };

// Strong: each state carries only what it needs
type State =
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };
```

With the strong version, `data` can only be read after you check that the status is `"success"`.

### 7. Validate at the edges, trust the inside

Inside your program, types are trustworthy. At the **edges** (network responses, form input, files, `localStorage`), the data is unknown.

```
outside world  →  unknown  →  validate (type guard or schema)  →  typed data  →  your code
```

```ts
const raw: unknown = await response.json();
if (!isTodo(raw)) throw new Error("Unexpected data");
// from here on, raw is a Todo
```

### 8. `any` spreads, `unknown` protects

| | `any` | `unknown` |
|---|---|---|
| Can be assigned anything | Yes | Yes |
| Can be used without a check | Yes (dangerous) | No (must be narrowed) |
| Effect on surrounding code | Switches checking off and spreads | Forces a safe check |

A single `any` can quietly turn off type checking for everything that touches it.

### 9. Let inference work, annotate the boundaries

```ts
const count = 3;                        // inferred, no annotation needed
const names = ["Ada", "Grace"];         // string[], inferred

function add(a: number, b: number) {    // annotate parameters
  return a + b;                         // return type inferred
}

export function loadUser(id: number): Promise<User> {   // annotate exported return types
  // ...
}
```

### 10. Adopt TypeScript gradually

You can migrate a JavaScript project step by step:

1. Rename one file from `.js` to `.ts` and fix the errors
2. Allow existing JavaScript with `allowJs`
3. Add types to the most important files first (shared data shapes, API calls)
4. Turn on stricter options one at a time
5. Finish with `"strict": true`

---

<a id="mistakes"></a>

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Using `any` to silence an error | Use `unknown` and narrow it, or fix the type |
| Leaving `strict` off | Enable `"strict": true` in `tsconfig.json` |
| Trusting `as` on data from outside the program | Validate with a type guard or a schema library |
| Believing types exist at runtime | Types are erased: use real runtime checks for real data |
| `response.json()` gives `any` | Assign it to `unknown` and validate it |
| Overusing the non-null assertion `!` | Check for `null` and `undefined` instead |
| Using `// @ts-ignore` | Prefer `// @ts-expect-error` and write a reason |
| Writing `String`, `Number` or `Boolean` as types | Use lowercase `string`, `number` and `boolean` |
| Using `object` or `Function` as types | Describe the real shape or function signature |
| Annotating every variable | Let inference handle obvious values |
| Using `enum` for simple cases | A literal union or an `as const` object is lighter |
| Making many optional fields to model states | Use a discriminated union |
| Forgetting `await` | The value is a `Promise`, not the result |
| Treating a `catch` variable as an `Error` | It is `unknown`: check with `instanceof Error` |
| Ignoring `null` and `undefined` from `find` and `querySelector` | Check them before use, or use `?.` |
| Class property never assigned | Set it in the constructor, make it optional, or give it a default |
| Reading `array[0]` as always defined | Enable `noUncheckedIndexedAccess` and check for `undefined` |
| `Object.keys(obj)` returns `string[]` | Cast to `(keyof typeof obj)[]` only when you are sure |
| Importing a type as a value | Use `import type` |
| Mutating a `readonly` array or object | Copy it with spread, then change the copy |
| Missing types for a library | Install `@types/library-name` |
| Editor and build disagree | Make sure the editor uses the workspace TypeScript version and the right `tsconfig.json` |
| Fixing the last error first | Fix the **first** error first: others often follow from it |
| Adding types and thinking the code is secure | Types catch mistakes, not attacks: always validate on the server too |
| Putting secrets in front-end code | Never do this: types do not hide anything |

---

<a id="tips"></a>

## 💡 Quick Tips

- Hover over a variable in VS Code to see its inferred type
- Use `tsc --noEmit` in scripts and CI to check types without producing files
- Use the [TypeScript Playground](https://www.typescriptlang.org/play/) to test a type quickly and share it
- Derive types instead of repeating them: `typeof`, `keyof`, `ReturnType`, `Pick`, `Omit`
- Use `as const` to turn a list or object into precise, read-only literal types
- Use `satisfies` to check a value against a type without losing its exact type
- Use `type X = typeof value` to get a type from an existing object
- Use `readonly` for data that should not change
- Name types in `PascalCase`, and do not prefix interfaces with `I`
- Keep generic names meaningful when they are not obvious: `TItem`, `TData`, `TKey`
- Use `unknown` for caught errors and external data
- Add an exhaustive `never` check to every `switch` over a union
- Turn on `noUncheckedIndexedAccess` for safer array and object lookups
- Enable `skipLibCheck` to speed up builds
- Use `import type` to keep type-only imports out of the generated code
- Read compiler errors from the **bottom up** for complex types: the last line often names the real problem
- Prefer small, simple types over clever advanced ones: readability wins

---

<a id="roadmap"></a>

## 🗺️ Learning Roadmap

Work through the stages in order. Each stage builds on the one before it. Learn JavaScript first.

**Stage 1: Foundations**
- [ ] Install Node.js, TypeScript and set up a project with `tsc --init`
- [ ] Basic types: `string`, `number`, `boolean`, arrays
- [ ] Type annotations and type inference
- [ ] Compile and run your first `.ts` file

**Stage 2: Describing Data**
- [ ] Object types, optional and `readonly` properties
- [ ] `type` aliases and `interface`
- [ ] Union and intersection types
- [ ] Literal types and `as const`
- [ ] Tuples and `Record`

**Stage 3: Functions and Narrowing**
- [ ] Typed parameters, return types and optional parameters
- [ ] Function types and callbacks
- [ ] Type narrowing: `typeof`, `instanceof`, `in`
- [ ] Discriminated unions and exhaustive checks
- [ ] `unknown`, `any` and `never`

**Stage 4: Reusable Types**
- [ ] Generics: functions, interfaces, constraints
- [ ] Utility types: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`
- [ ] `keyof`, `typeof` and indexed access types
- [ ] Custom type guards

**Stage 5: Real Projects**
- [ ] Classes, access modifiers and interfaces
- [ ] Modules, `import type` and declaration files
- [ ] `tsconfig.json` options and strict mode
- [ ] Typing the DOM and `fetch` responses
- [ ] Validating external data (type guards or Zod)
- [ ] Testing, ESLint with typescript-eslint, and Prettier

**Stage 6: Advanced and Frameworks**
- [ ] Mapped, conditional and template literal types
- [ ] TypeScript with React (props, state, events, hooks)
- [ ] TypeScript on the server with Node.js
- [ ] Migrating a JavaScript project step by step

---

<a id="exercises"></a>

## 🧪 Practice Exercises

**🟢 Beginner**
- [ ] Add type annotations to a small JavaScript function and fix the errors TypeScript finds
- [ ] Write a function `add(a, b)` that only accepts numbers, then try calling it with text
- [ ] Create an interface for a `Book` (title, author, pages, optional year) and make an array of books
- [ ] Create a type for a traffic light that only allows `"red"`, `"yellow"` and `"green"`
- [ ] Write a function that returns the longest string in a `string[]`
- [ ] Enable `strict` and fix every error in a small project

**🟡 Intermediate**
- [ ] Write a `describe(value: string | number)` function that uses `typeof` narrowing
- [ ] Model a shape type (`circle`, `square`, `triangle`) as a discriminated union and write an `area()` function with an exhaustive `switch`
- [ ] Write a generic `firstItem<T>` and a generic `groupBy<T, K>` function
- [ ] Use `Partial`, `Pick` and `Omit` to build `UserUpdate`, `UserSummary` and `PublicUser` types from one `User` type
- [ ] Type a `fetch` call to a public API, and validate the response with a type guard
- [ ] Build a typed `localStorage` helper that returns a fallback on invalid data
- [ ] Create a class `Account` with `private` balance and `deposit` and `withdraw` methods

**🔴 Challenge**
- [ ] Write your own `MyPartial<T>`, `MyPick<T, K>` and `MyReadonly<T>` using mapped types
- [ ] Write a type `DeepReadonly<T>` that makes nested objects read-only
- [ ] Build a typed event emitter where `on("login", handler)` knows the payload type for each event
- [ ] Write a type `ElementType<T>` that extracts the item type from an array type
- [ ] Create a typed state machine for a checkout flow with a discriminated union
- [ ] Solve five easy challenges from [Type Challenges](https://github.com/type-challenges/type-challenges)

---

<a id="projects"></a>

## 🛠️ Mini Projects

| Project | Skills practiced | Level |
|---|---|---|
| Typed calculator | Functions, unions, narrowing | 🟢 Beginner |
| Contact book | Interfaces, arrays, optional fields | 🟢 Beginner |
| Typed to-do list | Interfaces, literal unions, DOM types | 🟡 Intermediate |
| Quiz app | Discriminated unions, state, score logic | 🟡 Intermediate |
| Weather app | Typed `fetch`, `Promise<T>`, validation | 🟡 Intermediate |
| Expense tracker | Generics, utility types, `localStorage` | 🟡 Intermediate |
| Typed API client | Generics, error handling, `unknown` | 🔴 Challenge |
| Command-line task manager (Node.js) | Modules, classes, file handling | 🔴 Challenge |
| Typed React app | Props, state, hooks, events | 🔴 Challenge |

**How to approach each project**

1. Write the **data types first** (interfaces and unions) before any logic
2. Turn on `"strict": true` from the start
3. Model states with a discriminated union instead of several optional fields
4. Type function parameters and exported return types, and let inference do the rest
5. Treat all outside data as `unknown` and validate it
6. Run `npx tsc --noEmit` often to catch errors early
7. Avoid `any`: if you need it, leave a comment explaining why
8. Finish by adding ESLint and a few tests

---

<a id="selfcheck"></a>

## ✅ Self-Check

You are comfortable with TypeScript basics if you can:

- [ ] Explain what TypeScript adds to JavaScript, and why types disappear at runtime
- [ ] Set up a project with `tsc --init` and turn on `strict`
- [ ] Explain the difference between `any`, `unknown` and `never`
- [ ] Write a type alias, an interface, and explain when to use each
- [ ] Combine types with unions and intersections
- [ ] Use literal types and `as const` to restrict values
- [ ] Narrow a union with `typeof`, `in` and a discriminant property
- [ ] Write a custom type guard
- [ ] Model states with a discriminated union and an exhaustive `switch`
- [ ] Write a generic function with a constraint
- [ ] Use `Partial`, `Pick`, `Omit` and `Record` correctly
- [ ] Use `keyof` and `typeof` to derive types
- [ ] Explain why `as` can be dangerous
- [ ] Type a `fetch` response and validate it before using it
- [ ] Read a compiler error and find its cause

---

<a id="glossary"></a>

## 📖 Glossary

| Term | Meaning |
|---|---|
| **Static typing** | Checking types before the program runs |
| **Type annotation** | Writing a type explicitly, such as `name: string` |
| **Type inference** | TypeScript working out a type automatically |
| **Structural typing** | Types match by their shape, not by their name |
| **Compiler (`tsc`)** | The tool that checks types and outputs JavaScript |
| **Transpile** | Convert code from one language or version to another |
| **Superset** | A language that includes all of another language and adds more |
| **Union type** | A type that can be one of several types |
| **Intersection type** | A type that combines several types into one |
| **Literal type** | A type that allows exactly one value, such as `"up"` |
| **Type alias** | A name for a type, created with `type` |
| **Interface** | A named description of an object shape |
| **Generic** | A type that takes other types as parameters |
| **Constraint** | A rule that limits what a generic can be (`extends`) |
| **Type narrowing** | Refining a broad type into a specific one using checks |
| **Type guard** | A check or function that narrows a type |
| **Discriminated union** | A union whose members share a literal property that tells them apart |
| **Exhaustive check** | A check that fails to compile if a union case is missed |
| **Utility type** | A built-in helper type such as `Partial` or `Pick` |
| **Mapped type** | A type that transforms every property of another type |
| **Conditional type** | A type that picks one of two types based on a condition |
| **Type assertion** | Telling the compiler to treat a value as a given type (`as`) |
| **`any`** | The type that turns off type checking |
| **`unknown`** | The safe type for values you must check before use |
| **`never`** | The type for values that can never occur |
| **Declaration file (`.d.ts`)** | A file that describes types for JavaScript code |
| **`@types`** | npm packages that provide types for JavaScript libraries |
| **`tsconfig.json`** | The file that configures the compiler |
| **Strict mode** | A group of compiler options that enables the strongest checks |
| **Type erasure** | Types being removed during compilation |

---

<a id="faq"></a>

## ❓ Frequently Asked Questions

**What is TypeScript?**
TypeScript is JavaScript with a type system. You describe the shape of your data, the compiler checks your code, and the result is compiled to plain JavaScript that runs anywhere.

**Is TypeScript a different language from JavaScript?**
It is a superset of JavaScript: all valid JavaScript is valid TypeScript, and TypeScript adds types and a few extra features. After compiling, only JavaScript remains.

**Can browsers run TypeScript?**
No. Browsers run JavaScript, so TypeScript is compiled first, usually by a build tool such as Vite. In Node.js you can also run `.ts` files with a tool like `tsx`, and recent Node.js versions have some built-in support (check the Node.js docs for your version).

**Do I need to learn JavaScript first?**
Yes. TypeScript builds on JavaScript, and most errors you will fix are about JavaScript behavior. Learn JavaScript well, then add TypeScript.

**Does TypeScript make my code faster?**
No. Types are removed at compile time, so there is no speed difference at runtime. The benefits are fewer bugs, better autocomplete and safer refactoring.

**Do types protect me at runtime?**
No. Types only exist while you write and build. If an API sends unexpected data, TypeScript cannot stop it. Validate outside data with type guards or a schema library such as Zod.

**What is the difference between `type` and `interface`?**
Both describe object shapes. Interfaces can be extended and can merge when declared twice. Types can also describe unions, tuples and primitives, and can use mapped and conditional types. Pick one style for your project and stay consistent.

**What is the difference between `any` and `unknown`?**
`any` turns type checking off, so you can do anything with it, including wrong things. `unknown` accepts any value too, but you must narrow it with a check before you can use it. Prefer `unknown`.

**Why should I avoid `any`?**
It silently disables checking, and the problem spreads to everything the value touches. You lose the main benefit of TypeScript. Use `unknown`, generics or a proper type instead.

**What does `strict` do and should I always turn it on?**
It enables a group of strong checks, including `strictNullChecks` and `noImplicitAny`. Yes, enable it in every new project. It catches the most bugs, and it is easier to start strict than to add it later.

**What are generics?**
Generics let you write one function, type or class that works with many types while staying type-safe. The type is passed in like a parameter, for example `Array<string>` or `Promise<User>`.

**What is the difference between `as` and a type guard?**
`as` just tells the compiler to trust you, and nothing is checked. A type guard is real code that checks a value at runtime, and TypeScript narrows the type based on it. Prefer type guards.

**What does `!` do after a variable?**
It is the non-null assertion: you tell TypeScript a value is not `null` or `undefined`. If you are wrong, the program crashes at runtime. Check the value with `if` or use `?.` when possible.

**What does `satisfies` do?**
It checks that a value matches a type, while keeping the value's more precise inferred type. It validates without widening.

**Should I use enums?**
Usually a literal union (`"admin" or "user"`) or an `as const` object is simpler and generates no extra JavaScript. Enums are fine when you want a real runtime object, or when a codebase already uses them.

**What are `.d.ts` files and `@types` packages?**
A `.d.ts` file contains types only. JavaScript libraries without built-in types get their types from `@types/library-name` packages (from DefinitelyTyped). If a library ships its own types, you do not need anything extra.

**Why does `JSON.parse` or `response.json()` return `any`?**
Because TypeScript cannot know what the data contains. Assign the result to `unknown` and validate it before using it.

**How do I migrate a JavaScript project to TypeScript?**
Do it gradually. Add TypeScript and a `tsconfig.json`, allow JavaScript files with `allowJs`, rename files to `.ts` one at a time, add types to shared data first, and turn on stricter options step by step.

**Should I use TypeScript for small projects?**
For a tiny script, plain JavaScript is fine. For anything that grows, is shared with others or lives for a long time, TypeScript usually saves time. Most frameworks now start new projects with TypeScript as an option.

**Why do I see errors in my editor but the project still builds?**
Your editor may be using a different TypeScript version or a different `tsconfig.json` than your build. Make sure VS Code uses the workspace version of TypeScript, and that the file is included by the `include` setting.

**How do I read a long, confusing error message?**
Read the first line to learn where the problem is, then read the **last** line, which usually names the actual mismatch. Fix the first error first, because later errors are often caused by it, and test the type in the TypeScript Playground if needed.