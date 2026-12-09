# Frontend Rules (React / Next.js)

Stack-specific layer for React frontends, Next.js App Router in particular.
The generic rules (`architecture.md`, `coding-standards.md`, `security.md`)
still apply.

## Folder structure

```
<frontend>/
  app/                     routes only (Next.js App Router)
    (group)/<route>/page.tsx
    layout.tsx, not-found.tsx, error.tsx, loading.tsx, globals.css
  components/
    ui/                    design-system primitives: Button, Container, Badge,
                           icons, section shells. No data fetching, no
                           business knowledge, no feature imports.
    layout/                the app shell: Header, Footer, Logo, theme toggle.
  features/<feature>/      everything one business area needs
    components/            its UI, including the route's <Name>Screen
    api.ts                 its endpoint calls (through lib/api)
    hooks.ts / use<X>.ts   its hooks
    <topic>.ts             its helpers, constants, local types
  lib/                     cross-cutting infrastructure, no UI:
    api/client.ts          the one HTTP client (base URL, auth, CSRF, errors)
    api/types.ts           API contract types mirroring the backend resources
    i18n, format, storage helpers
  public/                  static files (downloaded, never hotlinked)
```

`src/` is optional: either everything above lives under `src/` or nothing
does. Pick one per repo and keep it.

## Dependency direction

- `app` → `features` → `components` → `lib`. Never the other way:
  `components/ui` imports nothing from `features` or `app`; `lib` imports
  no components.
- A feature may use another feature's exported component or helper
  (e.g. the order screen renders `pricing`'s `PriceCalculator`), but no
  import cycles between features. When two features need the same thing,
  move it down to `components/` or `lib/`.
- Import through the `@/` alias only — no `../../` paths across folders.
  A sibling in the same folder (`./Panel`) is fine.
- No barrel `index.ts` files: they hide the real module, pull server and
  client code into the same bundle, and defeat tree shaking.

## Routes stay thin

- `page.tsx` / `layout.tsx` hold routing concerns only: params and search
  params, `metadata`, `revalidate`, server-side data loading, redirects.
  They render a feature component.
- A client page is a server `page.tsx` that renders the feature's
  `"use client"` `<Name>Screen`. The route can then still export
  `metadata`, and the client boundary stays where the interactivity is.
- A server page whose markup grows past ~200 lines splits its sections
  into `features/<feature>/components/`.
- Default exports only where Next.js requires them (pages, layouts,
  route files); named exports everywhere else.

## Components

- One main component per file, file named after it (`PascalCase.tsx`);
  small private helpers may stay in the same file. Hooks: `use<X>`.
  Other modules: `camelCase.ts`.
- Split a file at ~300 lines, by UI section (desktop/mobile variants,
  cards, forms), not by technical layer.
- `"use client"` as low in the tree as possible; server components by
  default.
- Props typed inline or with a local `type`; no `any`.
- Styling through the design tokens (Tailwind theme / CSS variables);
  no raw hex colours where a token exists.

## Data and state

- All HTTP goes through `lib/api` — no raw `fetch` to the backend from a
  component. Server components fetch with an explicit cache /
  `revalidate`.
- The server is the source of truth for prices, permissions and
  validation; the frontend only displays and pre-checks.
- Local state first, lift only when shared; add a global store only
  when prop drilling across features becomes a real problem.
- Only `NEXT_PUBLIC_*` variables reach the browser; never put secrets in
  them.

## Verification

- Typecheck (`tsc --noEmit`), lint when configured, and `npm run build`
  must pass.
- A structural refactor must not change output: compare the prerendered
  HTML of every static route before and after (ignoring hashed asset
  names) **and the generated CSS** (Tailwind only emits classes from the
  folders in its `content` globs — moving files into a new folder such as
  `features/` must add it there), then check the interactive routes in a
  browser.
