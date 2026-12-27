# How a project is laid out, and what ExaSpark builds

Read this before you create, move or restructure files, and when a site works here but not on ExaSpark.

- [The folder](#the-folder)
- [What gets built](#what-gets-built)
- [Connecting a website to its backend](#connecting-a-website-to-its-backend)
- [What exists only on ExaSpark](#what-exists-only-on-exaspark)
- [Rules in the project's own AGENTS.md](#rules-in-the-projects-own-agentsmd)
- [Parts of the starter](#parts-of-the-starter)

## The folder

```text
my-product/
├── builder/project-manifest.json   every project created on ExaSpark needs it
├── apps/
│   ├── web/                        a website: package.json, package-lock.json, app/
│   └── phone/                      the Android app, made with Expo
├── supabase/
│   ├── migrations/                 <YYYYMMDDHHMMSS>_<name>.sql, run in name order
│   └── functions/<slug>/index.ts   one file per Edge Function
├── design/canvas.json              Spark Canvas, with its .dc.html boards beside it
├── PRODUCT.md                      what the product is and which screens it has
└── DESIGN.md                       the colors, type and spacing its apps share
```

- With a `package.json` at the root, the root is the project's one app. Without it, every `apps/<name>` that has one is an app. A name has 1 to 24 lowercase letters, digits or hyphens, starts with a letter and does not end with a hyphen.
- A project holds up to five apps, one of them for Android. They share `supabase/`, `design/`, `builder/`, `PRODUCT.md` and `DESIGN.md`, which stay at the project root.
- `builder/project-manifest.json` is written by `exaspark init --create`. Commit it and leave its content alone. A project imported from GitHub needs none.
- A version holds up to 512 MB with its Git history. Photos of your own go into a site's `public/` folder, made only as large as the page shows them.
- `.env` files never leave this computer: `exaspark push` refuses them, also in old commits. `.env.example` may go.

## What gets built

| | Website | Android app |
|---|---|---|
| Made with | Next.js with the App Router, or a tool whose `npm run build` writes a static site to `dist/`, such as Vite | Expo SDK 58 |
| Packages | npm only. `npm ci` runs first, so `package-lock.json` is committed | The same |
| Versions | Next.js pinned to one exact version that ExaSpark supports. `exaspark check --remote` names them | The versions `npx expo install` picks |
| Time | The build has five minutes | Minutes for the first build, one or two when only JavaScript changed |

Not built: other server frameworks, `output: "export"`, incremental static regeneration (`revalidate`), partial prerendering, iPhone apps. A site made with one of these needs moving to Next.js or Vite first. Do it here, or give it to ExaSpark's Agent with `exaspark-delegate`. For a project imported from GitHub there is one more way: its Agent builds any site that ends up as static files, and the owner publishes it on the project's **Deliver** page.

`exaspark check` finds most of this in seconds. `exaspark check --remote` proves it with a real build that publishes nothing. It builds the newest version on ExaSpark, so push first, and one app at a time: `--app <name>` says which. For the Android app it checks the code and bundles its JavaScript, without making an APK.

## Connecting a website to its backend

`exaspark env pull` writes `NEXT_PUBLIC_SUPABASE_*` and `VITE_SUPABASE_*` to `.env.local`, so the site works on this computer. An app reads only the file in its own folder: `exaspark env pull --out apps/web/.env.local`. **ExaSpark's own build does not set those names.** A site that reads nothing else works here and finds no backend once it is published. `exaspark check` warns about it, and about a page that does not load the script below.

In the browser, load ExaSpark's settings before the app's code. The file holds the address and public key of the right backend: development for a preview, the live one for the live site.

```tsx
// Next.js: app/layout.tsx, first thing inside <body>
import Script from "next/script";

<Script src="/spk-runtime-config.js" strategy="beforeInteractive" />
```

```html
<!-- Vite: index.html, before the module script -->
<script src="/spk-runtime-config.js"></script>
```

Vite's build says that this script "can't be bundled without type="module" attribute". That is right, because the file is not part of the code. Leave the tag as it is.

Then ask it first, at the moment the client is needed, and fall back to the local names:

```ts
import { createClient, type SupabaseClient } from "@supabase/supabase-js";

type RuntimeConfig = { supabaseUrl?: string; supabaseAnonKey?: string; platformOrigin?: string };
let client: SupabaseClient | undefined;

export function getSupabase(): SupabaseClient {
  if (client) return client;
  const config = (globalThis as { __SPK_RUNTIME_CONFIG__?: RuntimeConfig }).__SPK_RUNTIME_CONFIG__ ?? {};
  const url = config.supabaseUrl || process.env.NEXT_PUBLIC_SUPABASE_URL; // Vite: import.meta.env.VITE_SUPABASE_URL
  const key = config.supabaseAnonKey || process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY;
  if (!url || !key) throw new Error("This site has no backend yet.");
  client = createClient(url, key);
  return client;
}
```

- Server code reads `process.env.SUPABASE_URL` and `process.env.SUPABASE_ANON_KEY`, both here and on ExaSpark.
- Do not commit `public/spk-runtime-config.js`. The build writes it. On this computer it is missing, which only leaves a line in the browser's console.
- A project imported from GitHub does not get that file. Set the names in its build config instead, for Next.js in `next.config.mjs`:

  ```js
  export default {
    env: {
      NEXT_PUBLIC_SUPABASE_URL: process.env.SUPABASE_URL ?? "",
      NEXT_PUBLIC_SUPABASE_ANON_KEY: process.env.SUPABASE_ANON_KEY ?? "",
      // For "Continue with Google" (exaspark-backend).
      NEXT_PUBLIC_SPK_PLATFORM_ORIGIN: process.env.SPK_PLATFORM_ORIGIN ?? "",
    },
  };
  ```

- An Expo app needs nothing: its builds get `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`.

## What exists only on ExaSpark

Preview and live deployments of an app with server code get these in `process.env`. On this computer they are missing, so handle their absence and try these parts on a preview.

| Names | For | Skill |
|---|---|---|
| The project's secrets (`exaspark secrets set <NAME>`) | Your own keys for other services | `exaspark-backend` |
| `SPK_PAYMENT_RUNTIME_API_URL`, `SPK_PAYMENT_RUNTIME_CREDENTIAL` | Products, checkout and entitlements, once payments are connected | `exaspark-payments` |
| `SPK_APP_RUNTIME_API_URL`, `SPK_APP_RUNTIME_CREDENTIAL` | Services the owner has connected | `exaspark-connectors` |

ExaSpark also serves the live site's `robots.txt` and `sitemap.xml`. Add your own only when the user wants other rules. Leave `metadataBase` unset: published pages complete their addresses with their own host. For a good link preview give each page its own title and description, and the site an `openGraph` image of about 1200 × 630.

## Rules in the project's own AGENTS.md

A project made on ExaSpark carries `AGENTS.md` files for the Agent in its cloud workspace. Follow what they say about the code, the components, the design and the product. What they say about the workspace is not about this computer: there you may install packages, run `npm run dev` and `npm run build`, and use your own browser. The tools they name have these commands:

| Named there | Here |
|---|---|
| `enable_managed_backend` | `exaspark backend enable` |
| `db_inspect_schema`, `list_tables` | `exaspark db schema` |
| `db_apply_migration`, `apply_migration` | `exaspark db migrations apply <path>` |
| `db_list_migrations` | `exaspark db migrations list` |
| `db_read_sql` | `exaspark db query <sql>` |
| `db_execute_sql`, `execute_sql` | `exaspark db execute <sql>` |
| `db_get_logs` | `exaspark db logs` |
| `bootstrap_owner_admin` | `exaspark auth-config bootstrap-admin` |
| `set_managed_google_sign_in` | `exaspark auth-config set --google on` |
| `deploy_edge_function` | `exaspark functions deploy <slug>` |
| `get_payment_status`, `start_payment_connection`, `create_payment_product` and the like | `exaspark payments status`, `exaspark payments connect` and the rest of `exaspark-payments` |
| `check_production_build` | `exaspark check --remote` |
| `deploy_project` | `exaspark deploy` |
| `spk_preview_status`, `spk-browser-check` | Your own development server and browser, or `exaspark preview deploy` |
| `spk_design_publish` | Commit the files under `design/`, then `exaspark push` |

## Parts of the starter

A website made on ExaSpark comes with parts to use instead of writing them again. A repository from elsewhere does not have them. If it needs one, ask ExaSpark's Agent to add it, then pull.

| Part | What it does |
|---|---|
| `components/ui`, `components/app` | Buttons, forms, dialogs and tables, the page frame, and loading, empty and error states |
| `lib/supabase.ts` | `getSupabase()`, connected as described above |
| `lib/supabase-server.ts` | `requireServerSupabase(accessToken)` for a signed-in caller, `createPublicServerSupabase()` for anyone |
| `features/auth`, `lib/auth-context.tsx` | Sign-in, sign-up, password reset, `/auth/callback`, `useAuth()` |
| `features/admin` | A management dashboard at `/admin`. Its `README.md` has the steps |
| `lib/payments.ts`, `components/payments.tsx` | Products, checkout, billing portal, subscription gates |
| `lib/payment-runtime-route.ts` | The server route behind them, to re-export from `app/api/spk/payments/[...paymentPath]/route.ts` |
| `lib/spk-connectors.ts` | `callConnector(slug, tool, args)` for connected services, in server code only |

The Android starter has its own `AGENTS.md`, `REGISTRY.md` ("I want X, use this part") and `docs/`.
