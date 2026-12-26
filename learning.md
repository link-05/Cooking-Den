# Learning Reference — Syntax & Vocabulary

A lookup table for the syntax and terminology used in this codebase.

**How this differs from `step_learning.md`:** that file is the *narrative* — what we
built at each step and why, in build order. This file is the *dictionary* — look up a
keyword, a symbol, or a term when you hit it. Nothing here is in build order; jump
straight to what you need.

Every example is drawn from real code in this repo, with the file path so you can go
read it in context.

---

## Contents

1. [Symbols you can't search for](#1-symbols-you-cant-search-for)
2. [Vocabulary — the whole stack](#2-vocabulary--the-whole-stack)
3. [TypeScript syntax](#3-typescript-syntax)
4. [React syntax](#4-react-syntax)
5. [Next.js conventions](#5-nextjs-conventions)
6. [Tailwind CSS](#6-tailwind-css)
7. [Python syntax (for a TypeScript reader)](#7-python-syntax-for-a-typescript-reader)
8. [FastAPI & Pydantic](#8-fastapi--pydantic)
9. [SQL & database vocabulary (step 7 preview)](#9-sql--database-vocabulary-step-7-preview)
10. [Command reference](#10-command-reference)
11. [Error messages decoded](#11-error-messages-decoded)

---

## 1. Symbols you can't search for

Punctuation is ungoogleable. Start here.

### TypeScript / JavaScript

| Symbol | Name | What it does |
|---|---|---|
| `?.` | Optional chaining | `pathname?.startsWith("/cook")` — if `pathname` is `null`/`undefined`, the whole expression is `undefined` instead of throwing. |
| `??` | Nullish coalescing | `process.env.X ?? ""` — use the left side unless it's `null` or `undefined`. Unlike `\|\|`, it does **not** fall through on `0` or `""`. |
| `?.()` | Optional call | `onStart?.()` — call the function only if it exists. Used for optional props. |
| `?:` | Optional property | `onStart?: () => void` in an interface — the property may be absent. |
| `!` (suffix) | Non-null assertion | `foo!.bar` — "trust me, not null." Avoid; it switches off the check rather than handling it. |
| `\|` (in types) | Union | `string \| null` — either a string or null. |
| `=>` | Arrow function | `() => setOpen(true)` — shorthand function. Also the return-type arrow in `() => void`. |
| `...` | Spread / rest | `[summary, ...without]` builds a new array. In params, `(...args)` collects them. |
| `` ` `` | Template literal | `` `cd_recipe_${id}` `` — string interpolation. |
| `${}` | Interpolation slot | Only valid inside backticks. |
| `<T>` | Generic | `useState<Phase>("idle")` — "a `useState` specialised to hold a `Phase`." |
| `as` | Type assertion | `JSON.parse(raw) as Recipe` — "treat this `any` as a `Recipe`." No runtime check happens. |
| `as const` | Const assertion | `{...} as const` on `KEYS` in `lib/store.ts` — makes properties readonly and types them as exact literals rather than `string`. |
| `_` (prefix) | Private by convention | `_MOCK_RECIPE` — "internal, don't import this." Not enforced. |

### Python

| Symbol | Name | What it does |
|---|---|---|
| `:` (in params) | Type annotation | `req: ParseRequest` — the parameter's type. In FastAPI this *is* the validation. |
| `->` | Return annotation | `-> ParseResponse` — what the function returns. |
| `\|` (in types) | Union | `str \| None` — Python 3.10+ equivalent of TypeScript's `string \| null`. |
| `@` | Decorator | `@router.post("/parse")` — wraps the function below it, registering it as a route. |
| `**` (in calls) | Keyword unpacking | `Recipe(**data)` — spread a dict into named arguments. |
| `*` (in calls) | Positional unpacking | `f(*items)` — spread a list into positional arguments. |
| `_` | Throwaway | `for _ in range(3)` — "I don't need this value." |
| `"""` | Docstring | The block at the top of `apps/api/app/routers/parse.py`. Documentation, not a comment. |
| `f"..."` | f-string | `f"id={x}"` — Python's template literal. |

### Shell

| Symbol | What it does |
|---|---|
| `--flag` | Long option: `uv run uvicorn app.main:app --reload` |
| `-f` | Short option, often bundled: `-rf` = `-r -f` |
| `\|` | Pipe — send one command's output into the next |
| `>` / `>>` | Redirect to file (overwrite / append) |
| `&&` | Run the next command only if this one succeeded |
| `$VAR` | Environment variable substitution |
| `.` / `..` | Current directory / parent directory |

---

## 2. Vocabulary — the whole stack
Khaihern suggestion: reliable sources - chatgpt recipe have issues so want a reliable way to get recipe, video help with recipe cooking, cooking utensils might be different, take picture of utensil, AI model 3d rendering of the recipe. 
### Architecture

| Term | Meaning |
|---|---|
| **Monorepo** | One git repo holding multiple deployable apps. Here: `apps/web` + `apps/api`. |
| **Workspace** | One package inside a monorepo. Defined by `pnpm-workspace.yaml`. |
| **Frontend** | Code producing what the user sees. `apps/web`. |
| **Backend** | Code owning data and business logic. `apps/api`. |
| **Client** | The browser. |
| **Server** | The machine running your code. |
| **API** | A contract for programs to talk to each other. Here: HTTP + JSON. |
| **Endpoint** | One callable URL + method pair, e.g. `POST /parse`. |
| **Route** | A URL pattern mapped to code. |
| **Middleware** | Code that runs *between* request arrival and route handling. Auth checks, CORS, logging. |
| **ORM** | Object-Relational Mapper — write Python classes, it writes SQL. SQLAlchemy. |
| **Migration** | A versioned, committed schema change. Alembic. |
| **Serialization** | Turning an in-memory object into text (JSON) for transmission. Deserialization is the reverse. |
| **Idempotent** | Safe to run twice with the same result. `alembic upgrade head` is idempotent. |

### HTTP

| Term | Meaning |
|---|---|
| **Method / verb** | `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (remove), `OPTIONS` (ask permission — the CORS preflight). |
| **Status code** | `200` OK · `201` Created · `204` No Content · `307` Temporary Redirect (Clerk's sign-in bounce) · `400` Bad Request · `401` Unauthenticated · `403` Forbidden · `404` Not Found · `422` Unprocessable Entity (Pydantic validation failure) · `500` Server Error. **4xx = you sent something wrong. 5xx = the server broke.** |
| **Header** | Metadata on a request/response: `Content-Type: application/json`. |
| **Body / payload** | The actual data. |
| **Origin** | scheme + host + port. `http://localhost:3000` and `http://localhost:8000` are **different origins** — same host, different port. |
| **CORS** | Cross-Origin Resource Sharing. Response headers that *grant* a browser permission to read a cross-origin response. Configured in `apps/api/app/main.py`. |
| **Preflight** | The automatic `OPTIONS` request a browser sends before certain cross-origin calls. |
| **Same-origin policy** | The browser rule CORS exists to relax. **Enforced by the browser, not the server** — which is why `curl` works when the app doesn't. |

### Runtime

| Term | Meaning |
|---|---|
| **ASGI** | Asynchronous Server Gateway Interface. The contract between a Python web server and a Python framework. |
| **uvicorn** | The ASGI *server* — speaks HTTP to the network. |
| **FastAPI** | The ASGI *application* — your code. uvicorn translates between them. |
| **Event loop** | The single thread that juggles all async work. Blocking it stalls every request, which is why we need `asyncpg` rather than a synchronous driver. |
| **Hydration** | React re-attaching event handlers to server-rendered HTML in the browser. |
| **Bundle** | All your JS compiled into files the browser downloads. Smaller is faster — the reason server components matter. |
| **Build time vs. runtime** | Build = when `next build` runs. Runtime = when a user hits the page. `NEXT_PUBLIC_*` vars are baked in at **build** time. |

### Storage (what this app uses today)

| Term | Scope | Survives | Used for |
|---|---|---|---|
| `localStorage` | Per origin | Browser restarts | Recipes + collections — `lib/store.ts` |
| `sessionStorage` | Per tab | Nothing; dies with the tab | Recipe handoff in `url-input.tsx` |
| Cookie | Per origin | Configurable | Clerk's session |

All three store **strings only** — hence `JSON.stringify` on write and `JSON.parse` on read.

---

## 3. TypeScript syntax

### `interface` — the shape of an object

```ts
// apps/web/lib/types/index.ts
export interface StepTimer {
  id: string;
  label: string;
  duration_seconds: number;
  prep_buffer_seconds: number;
}
```

`export` makes it importable. Field names here deliberately mirror the Python schemas
in `apps/api/app/schemas.py` and the Postgres column names exactly — `duration_seconds`,
not `durationSeconds`. One naming scheme across three languages means zero mental
translation.

**Types vanish at runtime.** `interface` compiles to nothing. It catches mistakes while
you write; it cannot validate data arriving from the network. That's the job Pydantic
does on the Python side.

### `type` — alias for any type, not just objects

```ts
// apps/web/app/components/cooking-timer.tsx
type Phase = "idle" | "prep" | "running" | "paused" | "expired" | "done";
```

This is a **union of string literals** — a value of type `Phase` can only ever be one of
those six exact strings. Typo `"runnning"` and the compiler stops you. This is how you
model a state machine in TypeScript.

Rule of thumb: `interface` for object shapes, `type` for unions and aliases.

### Generics — a type parameter

```ts
// apps/web/lib/store.ts
function read<T>(key: string, fallback: T): T {
```

`T` is a placeholder filled in at each call site. `read<RecipeSummary[]>(...)` returns
`RecipeSummary[]`; `read<Collection[]>(...)` returns `Collection[]`. One function, exact
types everywhere — no `any`.

### Destructuring

```ts
// apps/web/app/components/cooking-timer.tsx
export default function CookingTimer({ timer, onStart, onComplete }: Props) {
```

Pull named fields out of an object in the parameter list. Equivalent to taking
`props: Props` and then writing `props.timer`, `props.onStart`. React components use this
almost universally.

```ts
const { recipe } = await parseUrl(url.trim());   // apps/web/app/components/url-input.tsx
```

The response is `{ recipe: {...} }`; this grabs just the `recipe` field.

### `import type`

```ts
import type { ParseResponse } from "@/lib/types";
```

"Import this for type-checking only; erase it from the output." Since types don't exist
at runtime, this avoids emitting a pointless import.

### The `@/` alias

Configured in `apps/web/tsconfig.json`:

```json
"paths": { "@/*": ["./*"] }
```

`@/lib/types` always means `apps/web/lib/types`, regardless of how deep the importing
file sits. Beats counting `../../../`, and survives moving files.

### `strict: true`

Also in `tsconfig.json`. Turns on every safety check — most importantly
`strictNullChecks`, which forces you to handle the `null` case before using a value. It's
why `recipe` is typed `Recipe | null` in `app/recipe/[id]/page.tsx` and why the component
*must* render a loading state before touching `recipe.title`.

---

## 4. React syntax

### Component

A function returning JSX. **Must** start with a capital letter — that's how JSX
distinguishes `<RecipeView />` (your component) from `<div />` (an HTML tag).

### JSX

HTML-like syntax inside JavaScript. The gotchas:

| JSX | HTML | Why |
|---|---|---|
| `className` | `class` | `class` is a reserved JS word |
| `onClick` | `onclick` | camelCase for all handlers |
| `{expression}` | — | Curly braces drop into JS: `{recipe.title}` |
| `<>...</>` | — | **Fragment** — group elements without adding a wrapper `<div>`. Used in `recipe-view.tsx`. |
| `{/* ... */}` | `<!-- -->` | Comments inside JSX |
| `&rsquo;` | same | HTML entity for an apostrophe — needed because a bare `'` can confuse JSX. See `add-recipe-tile.tsx`. |
| Self-closing | — | `<UrlInput />` — the trailing slash is mandatory for childless elements |

### `useState` — a value that triggers re-render when changed

```ts
const [url, setUrl] = useState("");
//     ^value ^setter      ^initial
```

Array destructuring; the names are yours. Calling `setUrl("x")` schedules a re-render.
**Mutating a value directly does nothing** — React only notices the setter.

The functional form matters when the new value depends on the old:

```ts
// apps/web/app/components/cooking-slideshow.tsx
setIndex((i) => (i >= total - 1 ? i : i + 1));
```

Pass a function and React hands you the guaranteed-current value. Use this whenever
you're computing from the previous state.

### `useEffect` — run code after render

```ts
useEffect(() => {
  // the effect
  return () => { /* cleanup */ };
}, [dependencies]);
```

Three parts, each with a precise job:

- **The body** runs after render — for things outside React: timers, event listeners, `localStorage`, network calls.
- **The return** is the *cleanup*. React calls it before the next run and on unmount. `cooking-timer.tsx` returns `() => clearInterval(id)` — skip it and you leak an interval every re-render.
- **The dependency array** controls when it re-runs: `[]` = once on mount; `[id]` = whenever `id` changes; omitted = every render (almost always a bug).

```ts
// apps/web/app/cook/[id]/page.tsx — runs once per id
useEffect(() => {
  const loaded = getFullRecipe(id);
  if (loaded) setRecipe(loaded);
  else setNotFound(true);
}, [id]);
```

### `useRef` — a value that does *not* trigger re-render

```ts
// apps/web/app/components/cooking-timer.tsx
const startedAtRef = useRef<number | null>(null);
startedAtRef.current = Date.now();   // always via .current
```

**The distinction that matters:** `useState` is for data the UI displays. `useRef` is for
data the logic needs but the UI doesn't show. In the timer, `remaining` and `phase` are
state (they're on screen); `startedAtRef` and `phaseDurationRef` are refs (bookkeeping).
Writing a ref 4× a second costs nothing; writing state 4× a second re-renders 4× a second.

### `useCallback` and `useMemo` — identity stability

```ts
const goNext = useCallback(() => { ... }, [total]);
const allStartedDone = useMemo(() => { ... }, [started, completed]);
```

Every render creates brand-new function and object values. If one of those lands in a
dependency array, the dependent effect re-runs every single render. `useCallback`
(functions) and `useMemo` (computed values) return the *same* reference until a dependency
changes, breaking that loop. `cooking-step.tsx` uses both.

### Custom hooks

Any function named `use*` that calls other hooks. `lib/hooks/use-library.ts` bundles three
pieces of state plus four mutations into one reusable unit:

```ts
const { recipes, collections, memberships, createCollection, ... } = useLibrary();
```

The page gets library data without knowing `localStorage` exists. Swapping to real API
calls in step 8 means editing this one file.

### Props

Data passed parent → child, read-only:

```tsx
<CookingTimer timer={timer} onStart={() => handleStart(timer.id)} />
```

`timer` is data flowing down; `onStart` is a **callback prop** — a function the child
calls to notify the parent. Data down, events up. That's the whole model.

### `key`

```tsx
{filteredRecipes.map((recipe) => <RecipeCard key={recipe.id} ... />)}
```

Required on list items so React can track identity across renders. **Use a stable id, not
the array index** — index keys break when the list reorders.

`key` has a second, deliberate use in `cooking-slideshow.tsx`:

```tsx
<CookingStep key={step.id} step={step} ... />
```

Changing a `key` makes React **destroy and recreate** the component, resetting all its
state. That's how advancing a slide wipes the previous step's timers clean — no manual
reset logic needed.

### Conditional rendering

```tsx
{error && <p>{error}</p>}                   // render only if truthy
{isLast ? "Finish cooking" : "Next step"}   // ternary for either/or
if (notFound) return <NotFound />;           // early return for whole-component states
```

⚠️ `&&` with a **number** on the left renders the number: `{items.length && <List/>}`
prints `0` on an empty array. Use `items.length > 0 && ...`.

---

## 5. Next.js conventions

> ⚠️ **This repo is Next.js 16.2.4.** Several conventions changed from 14/15, and most
> tutorials online are still on the old ones. `apps/web/AGENTS.md` sets the rule: check
> `apps/web/node_modules/next/dist/docs/` before trusting any outside source. Everything
> below was verified against those bundled docs.

### Filename conventions

| File | Role |
|---|---|
| `page.tsx` | A visitable URL. Default-export a component. |
| `layout.tsx` | Persistent wrapper. Receives `children`. Does **not** re-render on navigation. |
| `route.ts` | API endpoint. Export functions named `GET`, `POST`, … |
| `loading.tsx` | Auto-shown while a server component loads |
| `not-found.tsx` | 404 UI |
| `error.tsx` | Error boundary (must be a client component) |
| `proxy.ts` | Runs before every request. **Renamed from `middleware.ts`** — the old name is deprecated in 16. |

### Folder → URL

| Folder | URL | Notes |
|---|---|---|
| `app/page.tsx` | `/` | |
| `app/library/page.tsx` | `/library` | |
| `app/recipe/[id]/page.tsx` | `/recipe/abc` | `[id]` = one dynamic segment |
| `app/cook/[id]/page.tsx` | `/cook/abc` | |
| `app/sign-in/[[...sign-in]]/page.tsx` | `/sign-in`, `/sign-in/factor-one`, … | `[[...x]]` = optional catch-all; Clerk needs it for multi-step flows |
| `app/api/parse/route.ts` | `POST /api/parse` | |

Bracket forms: `[id]` one segment · `[...slug]` one-or-more · `[[...slug]]` zero-or-more
· `(name)` route group, organises files **without** adding a URL segment.

### Server vs. Client Components — the core concept

**Everything in `app/` is a Server Component by default.** It runs on the server, produces
HTML, and its JavaScript never reaches the browser.

`"use client"` at the top of a file opts into the browser: the code gets bundled, shipped,
and hydrated. Only then can you use `useState`, `useEffect`, event handlers, `window`, or
`localStorage`.

| Server Component (default) | Client Component (`"use client"`) |
|---|---|
| Runs once, on the server | Runs on server (initial HTML) **and** browser |
| Ships **zero** JS | Adds to the bundle |
| ✅ `await` directly in the component | ❌ no top-level await |
| ✅ secrets, direct DB access | ❌ everything here is public |
| ❌ no hooks, no `onClick` | ✅ hooks and handlers |

**In this repo:**

| File | Kind | Why |
|---|---|---|
| `app/page.tsx` | Server | Static copy — zero JS |
| `app/layout.tsx` | Server | Structure only |
| `app/components/recipe-view.tsx` | Server | Pure presentation from a prop |
| `app/components/auth-blurb.tsx` | Server | Static marketing text |
| `app/components/url-input.tsx` | **Client** | `useState` + `onSubmit` |
| `app/components/site-header.tsx` | **Client** | `usePathname()`, `useUser()` |
| `app/components/cooking-timer.tsx` | **Client** | `setInterval`, refs |
| `app/library/page.tsx` | **Client** | reads `localStorage` |

**The rule: push `"use client"` as deep as possible.** `app/page.tsx` stays a server
component and renders `<UrlInput />`; only `url-input.tsx` is marked client. The static
hero ships no JavaScript at all.

**`"use client"` is contagious downward** — anything a client component imports also
becomes client code. `add-recipe-tile.tsx` is client, so the `url-input.tsx` it imports is
too.

### Dynamic params — different in server vs. client

**Server component** — `params` is a **Promise** and must be awaited (verified in
`node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/page.md`):

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
}
```

**Client component** — use the hook instead, which is what this repo does:

```tsx
// apps/web/app/recipe/[id]/page.tsx
const { id } = useParams<{ id: string }>();
```

Pre-15 tutorials show `params.id` accessed synchronously in a server component. That's
deprecated.

### Navigation

```tsx
import Link from "next/link";
<Link href="/library">Library</Link>        // declarative — prefetches automatically
```

```tsx
const router = useRouter();                  // from "next/navigation", client only
router.push(`/recipe/${recipe.id}`);         // imperative — after an async action
```

Use `<Link>` for anything a user clicks directly. Use `router.push` when navigation
follows a side effect, as in `url-input.tsx` after a successful parse.

⚠️ Import from `next/navigation`, **not** the old `next/router`.

### Route Handlers

```ts
// apps/web/app/api/parse/route.ts
export async function POST(request: NextRequest) {
  const body = (await request.json()) as ParseRequest;
  return NextResponse.json(MOCK_RECIPE);
}
```

The exported function name *is* the HTTP method. This file is the offline fallback mock —
the live path now goes to FastAPI via `lib/api/index.ts`.

### `proxy.ts`

```ts
// apps/web/proxy.ts
const isProtectedRoute = createRouteMatcher(["/library(.*)", "/cook(.*)"]);
export default clerkMiddleware(async (auth, req) => {
  if (isProtectedRoute(req)) await auth.protect();
});
export const config = { matcher: [ ... ] };
```

Runs before any page renders. Hit `/library` signed-out → **307 redirect**, and the page
component never executes. `config.matcher` exists only to skip static assets.

Per the bundled docs, the file must export a single function — default, or named `proxy`.
Multiple proxies in one file are unsupported.

### Environment variables

```ts
const API_URL = process.env.NEXT_PUBLIC_API_URL ?? "";
```

| Prefix | Visible to | Example |
|---|---|---|
| `NEXT_PUBLIC_*` | Browser **and** server | `NEXT_PUBLIC_API_URL` |
| no prefix | Server only | `CLERK_SECRET_KEY` |

Two consequences worth memorising:

1. **Never prefix a secret.** Prefixing is publishing.
2. `NEXT_PUBLIC_*` values are **substituted into the bundle at build time**, not read at
   runtime. Change one → restart the dev server, or nothing happens.

`.env.local` is gitignored; `.env.local.example` is committed and documents which keys are
needed, without values.

---

## 6. Tailwind CSS

Instead of writing CSS, you compose utility classes in `className`.

> ⚠️ **Tailwind 4.** `app/globals.css` starts with `@import "tailwindcss"` — there is no
> `tailwind.config.js` and no `@tailwind base/components/utilities`. Older tutorials will
> tell you otherwise.

### Reading a class string

```
flex flex-col items-center gap-3 rounded-2xl border border-zinc-200 p-5 dark:bg-zinc-900
└──────────── layout ────────────┘ └──── appearance ─────────────────┘ └── variant ──┘
```

| Family | Examples | CSS equivalent |
|---|---|---|
| Layout | `flex` `grid` `hidden` | `display` |
| Direction | `flex-col` `flex-row` | `flex-direction` |
| Main axis | `justify-between` `justify-center` | `justify-content` |
| Cross axis | `items-center` `items-baseline` | `align-items` |
| Gap | `gap-3` `gap-4` | `gap` |
| Padding/margin | `p-5` `px-6` `py-3` `mt-3` | `padding` / `margin` |
| Size | `h-32` `w-32` `max-w-xl` `flex-1` | `height` / `width` / `flex-grow` |
| Text | `text-sm` `font-semibold` `tracking-tight` | font properties |
| Color | `text-zinc-900` `bg-orange-500` `border-zinc-200` | `color` etc. |
| Radius | `rounded-lg` `rounded-full` | `border-radius` |

**The numbers:** spacing is in units of `0.25rem` (4px) — `p-5` = 20px. Colors run `50`
(lightest) → `950` (darkest).

**Axis shorthand:** `x` = horizontal, `y` = vertical. `px-6 py-3` = 24px sides, 12px top
and bottom.

### Variants — the `prefix:` syntax

A prefix means "apply only under this condition":

| Prefix | Condition |
|---|---|
| `hover:` `focus:` `active:` | Interaction state |
| `disabled:` | Element is disabled |
| `dark:` | Dark mode |
| `sm:` `md:` `lg:` | Screen ≥ breakpoint |

**Tailwind is mobile-first.** Unprefixed = all sizes; `md:w-56` = "56 *only* at medium
and up." So `flex-col md:flex-row` in `library/page.tsx` stacks on phones, goes
side-by-side on desktop.

Stackable: `dark:hover:bg-orange-950/20` — dark mode *and* hovering. The `/20` is **opacity**
(20%), valid on any color.

### Dynamic classes

```tsx
className={`... border-4 ${ringColor} transition-colors`}
```

Template literal + a variable. In `cooking-timer.tsx`, `ringColor` is computed from
`phase` via a ternary chain, so the ring is amber in prep, orange running, emerald done,
rose expired.

⚠️ Tailwind scans source files for **complete** class strings. `` `text-${color}-500` ``
will not work — the class never appears literally, so it isn't generated. Always write
whole class names and switch between them.

---

## 7. Python syntax (for a TypeScript reader)

### The things that will trip you

| Concept | TypeScript | Python |
|---|---|---|
| Blocks | `{ }` | **Indentation** (4 spaces). Whitespace is syntax. |
| Statement end | `;` | newline |
| Null | `null` / `undefined` | `None` |
| Booleans | `true` / `false` | `True` / `False` |
| And / or / not | `&&` `\|\|` `!` | `and` `or` `not` |
| Equality | `===` | `==` (and `is` for identity) |
| Comment | `//` | `#` |
| String interpolation | `` `${x}` `` | `f"{x}"` |
| Array | `string[]` | `list[str]` |
| Object/dict | `Record<string, str>` | `dict[str, str]` |
| Optional | `string \| null` | `str \| None` |
| Self reference | `this` | `self` (explicit first parameter) |
| Naming | `camelCase` | `snake_case` |

### Imports

```python
from datetime import datetime, timezone      # named import
from fastapi import APIRouter
from ..schemas import Ingredient, Recipe     # .. = parent package
```

Leading dots are **relative imports**: `.` = this package, `..` = parent. In
`apps/api/app/routers/parse.py`, `..schemas` resolves to `app/schemas.py`.

### `__init__.py`

An empty `__init__.py` marks a folder as a *package* so it can be imported. That's why
`apps/api/app/__init__.py` and `app/routers/__init__.py` exist and are empty — structural,
not functional.

### `async` / `await`

```python
async def parse(req: ParseRequest) -> ParseResponse:
```

Same idea as TypeScript: `async` marks a function as pausable, `await` waits without
blocking the thread. FastAPI handlers are `async` so one process can serve many concurrent
requests.

The current `parse()` has no `await` inside — it's `async` by convention, ready for step 7
when the DB call arrives. That's fine and idiomatic.

### Decorators

```python
@router.post("/parse")
async def parse(req: ParseRequest) -> ParseResponse:
```

`@something` passes the function below it to `something`, which can register or wrap it.
Here it registers `parse` as the handler for `POST /parse`. The function *name* is purely
internal — only the path and method matter to the outside world.

### Type hints are optional (except where they aren't)

Python doesn't enforce annotations at runtime by itself. **But FastAPI and Pydantic read
them and do enforce them.** In this codebase, annotations are load-bearing, not decoration.

---

## 8. FastAPI & Pydantic

### The central idea

```python
# apps/api/app/routers/parse.py
@router.post("/parse")
async def parse(req: ParseRequest) -> ParseResponse:
```

From those annotations alone, FastAPI:

1. Reads the JSON body
2. Validates it against `ParseRequest`
3. Returns **422** with field-level errors if it doesn't match
4. Hands you a typed object
5. Serializes the return value to JSON
6. Generates OpenAPI docs at `/docs`

**This is why `parse.py` contains no validation code.** The annotation *is* the validation.
Contrast with TypeScript, where types disappear at runtime — Pydantic's types are enforced
at runtime. Same syntax, fundamentally different guarantee.

### `BaseModel`

```python
# apps/api/app/schemas.py
class StepTimer(BaseModel):
    id: str
    label: str
    duration_seconds: int
    prep_buffer_seconds: int
```

Inherit from `BaseModel` and every annotated attribute becomes a validated field. Models
nest: `Step` has `timers: list[StepTimer]`, and validation recurses all the way down.

### Pydantic v2 methods

| Method | Does | TS analogue |
|---|---|---|
| `Model(**data)` | Construct + validate | — |
| `.model_copy(update={...})` | Copy with overrides | `{...obj, key: val}` |
| `.model_dump()` | → dict | `structuredClone` |
| `.model_dump_json()` | → JSON string | `JSON.stringify` |
| `.model_validate(data)` | Validate unknown data | a type guard |

In use:

```python
recipe = _MOCK_RECIPE.model_copy(update={"original_url": req.url})
```

Returns a **new** `Recipe`; the original is untouched. ⚠️ v1 used `.copy()`, `.dict()`,
`.json()` — all renamed in v2. Most search results are still v1.

### `APIRouter`

```python
router = APIRouter()                    # in routers/parse.py
app.include_router(parse.router)        # in main.py
```

A mini FastAPI app. One file per feature, each exporting `router`, all mounted in
`main.py`. Without this, step 14 arrives with a 2000-line `main.py`. With it,
`recipes.py`, `nutrition.py`, and `cost.py` each need one `include_router` line.

### Middleware

```python
# apps/api/app/main.py
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Wraps every request. Here it adds the CORS headers that let the browser on `:3000` read
responses from `:8000`. On deploy, the real Vercel domain must be appended — a guaranteed
first-deploy bug otherwise.

### Validate at import time

`_MOCK_RECIPE` in `parse.py` is built from real `Recipe(...)` objects at module import,
not as a plain dict. A typo or missing field therefore crashes the server **at startup**
rather than on the first user request. Fail loud, fail early — a pattern worth reusing for
any fixture data.

### `/docs`

Visit <http://localhost:8000/docs> with the server running. FastAPI generates an
interactive API explorer from your Pydantic models — fully typed request/response examples,
and you can fire real requests from the page. Free, always current.

### The type-sharing tax

`apps/web/lib/types/index.ts` and `apps/api/app/schemas.py` describe identical data in two
languages, maintained by hand. Add a field and you edit both; forget one and you get a
runtime mismatch TypeScript can't catch.

Field names mirror *exactly* to keep the translation mechanical. The eventual fix is
generating TS types from FastAPI's OpenAPI schema (`openapi-typescript`). Not yet — one
duplicated file is cheaper than a codegen pipeline at this size.

---

## 9. SQL & database vocabulary (step 7 preview)

Terms you'll meet as soon as Postgres lands. Here for when you hit them.

### Relational basics

| Term | Meaning |
|---|---|
| **Table** | A named grid. One per entity: `recipes`, `ingredients`, `steps`. |
| **Row / record** | One entry — one recipe. |
| **Column / field** | One attribute — `title`, `servings`. |
| **Primary key (PK)** | The column uniquely identifying a row. `id`. |
| **Foreign key (FK)** | A column pointing at another table's PK. `ingredients.recipe_id → recipes.id`. |
| **Index** | A lookup structure making queries on a column fast. PKs get one automatically. |
| **Constraint** | An enforced rule: `NOT NULL`, `UNIQUE`, `CHECK`. |
| **Nullable** | May be empty. `recipes.user_id` is nullable *for now* — Clerk→backend auth isn't wired yet. |
| **Join table** | A table existing only to link two others. `collection_recipes`. |
| **Cascade** | What happens to children when a parent is deleted. Delete a recipe → its ingredients should go too. |

### Relationship shapes in this schema

- **One-to-many** — one recipe has many ingredients. The FK lives on the *many* side (`ingredients.recipe_id`).
- **Many-to-many** — a recipe belongs to many collections, a collection holds many recipes. Needs the `collection_recipes` join table.
- **Nested one-to-many** — recipe → steps → step_timers. Each level holds an FK to its parent.

### Transactions

| Term | Meaning |
|---|---|
| **Transaction** | A group of statements that all succeed or all fail. |
| **Commit** | Make the changes permanent. |
| **Rollback** | Undo everything since the transaction began. |
| **ACID** | Atomicity, Consistency, Isolation, Durability — the guarantees Postgres gives. |

**Why it matters here:** `/parse` will insert a recipe *plus* its ingredients *plus* its
steps *plus* its timers. Fail halfway without a transaction and you've stored a recipe
with no steps. One transaction makes it all-or-nothing.

### SQL verbs

```sql
SELECT id, title FROM recipes WHERE user_id = '...' ORDER BY created_at DESC LIMIT 10;
INSERT INTO recipes (title, servings) VALUES ('Carbonara', 4) RETURNING id;
UPDATE recipes SET nutrition_calculated = true WHERE id = '...';
DELETE FROM recipes WHERE id = '...';
```

`RETURNING` is a Postgres convenience: insert and get the generated `id` back in one
round trip.

### The tooling

| Tool | Job |
|---|---|
| **PostgreSQL** | The database server. |
| **psql** | Its command-line client. |
| **SQLAlchemy** | The ORM — Python classes ↔ tables. |
| **asyncpg** | The async Postgres driver. A synchronous driver would block the event loop. |
| **Alembic** | Migrations — version control for schema. |
| **Docker Compose** | Runs Postgres in a container, no system install. |
| **Named volume** | Docker-managed disk that survives `docker compose down`. Without it, your data dies with the container. |

### SQLAlchemy 2.0 syntax you'll write

```python
class Recipe(Base):
    __tablename__ = "recipes"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    title: Mapped[str]
    nutrition_text: Mapped[str | None]
    ingredients: Mapped[list["Ingredient"]] = relationship(back_populates="recipe")
```

- `Mapped[X]` — the Python type; SQLAlchemy infers the SQL column type.
- `Mapped[str]` → `NOT NULL`. `Mapped[str | None]` → nullable. **The annotation decides nullability.**
- `mapped_column(...)` — extra column options.
- `relationship(...)` — not a column; it's the navigable link (`recipe.ingredients`).
- `back_populates` — names the mirror attribute on the other class, keeping both sides in sync.

⚠️ SQLAlchemy 1.x used `Column(String, nullable=False)`. Most tutorials are still 1.x. The
`Mapped[]` style is 2.0.

### Why SQLAlchemy and not SQLModel

SQLModel merges DB models and API schemas into one class. Tempting, but they diverge fast:
`raw_html` is a column that must **never** appear in an API response, and the API's
`Recipe` has nested `steps` while the `recipes` table has no such column. Keeping
`app/db/models.py` separate from `app/schemas.py` makes that boundary explicit.

### Alembic commands

```bash
uv run alembic revision --autogenerate -m "add recipes table"   # diff models vs DB, write migration
uv run alembic upgrade head                                     # apply pending migrations
uv run alembic downgrade -1                                     # undo the last one
uv run alembic current                                          # what's applied now
```

`head` = the newest migration. Every migration is a committed file, so production replays
the exact sequence you ran locally. **Always read an autogenerated migration before
applying it** — Alembic guesses, and occasionally guesses a destructive `DROP`.

---

## 10. Command reference

### Daily workflow

```bash
# Terminal 1 — backend
cd apps/api && uv run uvicorn app.main:app --reload

# Terminal 2 — frontend
pnpm dev            # from repo root; runs `pnpm --filter web dev`
```

- Frontend <http://localhost:3000>
- Backend <http://localhost:8000>
- API docs <http://localhost:8000/docs>

### pnpm

| Command | Does |
|---|---|
| `pnpm install` | Install everything from the lockfile (run at root) |
| `pnpm add <pkg>` | Add a runtime dependency |
| `pnpm add -D <pkg>` | Add a dev-only dependency |
| `pnpm remove <pkg>` | Remove one |
| `pnpm --filter web <script>` | Run a script in the package *named* `web` |
| `pnpm dev` / `build` / `lint` | Root shortcuts defined in `package.json` |

`--filter` matches the `"name"` in the package's own `package.json`, **not** the folder
name. Here they happen to differ: folder `apps/web`, name `web`.

### uv

| Command | Does |
|---|---|
| `uv sync` | Create `.venv/` if needed, install from `uv.lock` |
| `uv add <pkg>` | Add a runtime dependency |
| `uv add --dev <pkg>` | Add a dev-only dependency |
| `uv run <cmd>` | Run a command **inside the venv** |
| `uv lock` | Regenerate the lockfile |

**Always `uv run`.** Typing `uvicorn` bare hits system Python, which has no FastAPI
installed.

### Docker (step 7)

| Command | Does |
|---|---|
| `docker compose up -d` | Start services in the background |
| `docker compose down` | Stop and remove containers (named volumes survive) |
| `docker compose ps` | What's running |
| `docker compose logs -f db` | Follow a service's logs |
| `docker compose exec db psql -U cooked` | Open a SQL shell inside the container |

### Git

| Command | Does |
|---|---|
| `git status` | What's changed |
| `git diff` | Unstaged changes · `git diff --staged` for staged |
| `git add -p` | Stage interactively, hunk by hunk |
| `git log --oneline -10` | Recent commits |
| `git push cook main` | ⚠️ This repo's remote is named **`cook`**, not `origin` |

**A gotcha this repo already hit:** `.gitignore` only stops *new* files. Anything already
tracked stays tracked. Fixing it needs `git rm -r --cached <path>`.

### Debugging the API without a browser

```bash
curl -X POST http://localhost:8000/parse \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/recipe"}'
```

Remember: **curl ignores CORS.** If curl succeeds and the browser fails, it's CORS almost
every time.

---

## 11. Error messages decoded

| Message | Real cause |
|---|---|
| `Hydration failed` / `Text content did not match` | Server HTML ≠ first client render. Usually `Date.now()`, `Math.random()`, or `localStorage` read during render instead of in a `useEffect`. |
| `window is not defined` | Browser API touched in a server component. Add `"use client"`, or move it into `useEffect`. `lib/store.ts` guards with `typeof window === "undefined"`. |
| `useState only works in a Client Component` | Missing `"use client"` at the top of the file. |
| `Cannot read properties of null (reading 'title')` | Rendered before data arrived. Add the `if (!recipe) return <Spinner/>` guard. |
| `CORS policy: No 'Access-Control-Allow-Origin'` | Your origin isn't in `allow_origins` in `apps/api/app/main.py` — or the API isn't running. |
| `Failed to fetch` | API not running, wrong port, or `NEXT_PUBLIC_API_URL` unset. Check the backend terminal first. |
| `422 Unprocessable Entity` | Pydantic rejected the body. The response JSON names the exact field — read it. |
| `ModuleNotFoundError: No module named 'fastapi'` | Ran without `uv run`, so you're on system Python. |
| `Each child in a list should have a unique "key"` | Missing `key` on a `.map()` result. |
| `Maximum update depth exceeded` | `setState` in a `useEffect` whose dependency array contains a value that effect changes. Usually an unstable function or object identity — reach for `useCallback`/`useMemo`. |
| `307 Temporary Redirect` on `/library` | Working as intended — `proxy.ts` bounced an unauthenticated request to sign-in. |

---

## Where to look things up

1. **Next.js** — `apps/web/node_modules/next/dist/docs/` **first.** This repo is 16.2.4 and renamed several conventions; online results are mostly 14/15. (`apps/web/AGENTS.md` makes this a rule.)
2. **FastAPI** — <https://fastapi.tiangolo.com> — excellent, current.
3. **Pydantic** — <https://docs.pydantic.dev> — confirm you're reading **v2**, not v1.
4. **Tailwind** — <https://tailwindcss.com/docs> — confirm **v4**.
5. **React** — <https://react.dev> — the modern hooks docs.
6. **SQLAlchemy** — <https://docs.sqlalchemy.org> — confirm **2.0**, not 1.x.

**The recurring theme:** this stack moved fast and recently. Next 16, Tailwind 4, Pydantic
2, SQLAlchemy 2.0, React 19 — every one has a widely-documented older version whose syntax
no longer applies. When a snippet from the internet doesn't work, check the version before
you check your logic.
