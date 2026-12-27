# Building sign-in

The starter has all of this in `features/auth` and `lib/auth-context.tsx`. Read on when you write sign-in for another website, or when a sign-in goes wrong. `exaspark auth-config get --json` says which methods are on.

## Email

The normal `supabase-js` calls work: `signUp`, `signInWithPassword`, `signInWithOtp`, `verifyOtp`, `resetPasswordForEmail`. Links in those emails return to an allowed address, so name yours:

```ts
await supabase.auth.signInWithOtp({ email, options: { emailRedirectTo: `${location.origin}/auth/callback` } });
```

Allow this computer once with `exaspark auth-config set --redirect http://localhost:3000/auth/callback`. ExaSpark allows the live address and custom domains by itself. The live site has a list of its own: for one more address there, add `--env production`.

## Google and Apple, run by ExaSpark

Turn them on with `exaspark auth-config set --google on --apple on`. ExaSpark's own Google and Apple apps do the sign-in, so the owner needs no developer account. The button is therefore a link to ExaSpark, never `signInWithOAuth`:

```ts
const config = (globalThis as { __SPK_RUNTIME_CONFIG__?: { platformOrigin?: string } }).__SPK_RUNTIME_CONFIG__;

/** Whether ExaSpark runs this method for the site that asks. */
export async function isManaged(provider: "google" | "apple"): Promise<boolean> {
  if (!config?.platformOrigin) return false;
  const response = await fetch(`${config.platformOrigin}/app-sign-in/${provider}/status`).catch(() => null);
  return response?.ok ? (await response.json()).managed === true : false;
}

export function signInWith(provider: "google" | "apple"): void {
  const returnTo = `${location.origin}/auth/callback`;
  location.assign(`${config!.platformOrigin}/app-sign-in/${provider}?return_to=${encodeURIComponent(returnTo)}`);
}
```

- `platformOrigin` comes from `/spk-runtime-config.js`, as described in `references/project-files.md` of the `exaspark` skill. A project imported from GitHub does not have that file: use `process.env.NEXT_PUBLIC_SPK_PLATFORM_ORIGIN` there, which the build config described in the same place sets.
- The page `/auth/callback` has to exist. The visitor returns to it with the session after the `#` in the address, and `supabase-js` in the browser takes it from there by itself. Wait for `supabase.auth.getSession()`, then go on to the page they wanted.
- A client with `flowType: "pkce"` does not take it, and `createBrowserClient` of `@supabase/ssr` always makes such a client. Hand the session over on that page:

  ```ts
  const session = new URLSearchParams(location.hash.slice(1));
  const access_token = session.get("access_token");
  const refresh_token = session.get("refresh_token");
  if (access_token && refresh_token) {
    history.replaceState(null, "", location.pathname);
    await supabase.auth.setSession({ access_token, refresh_token });
  }
  ```

- A sign-in that did not finish returns with `error` and `error_code` in the address: `access_denied` (they stopped), `provider_disabled` (the method is off), `signup_disabled` (new people may not sign up), `server_error`. Show a sentence and the button again.
- **It works on the live site and in ExaSpark's own editor.** It does not return to `localhost` or to the address of a preview deployment. Test Google after publishing. Links in emails do not lead back to a preview either: sign in there with a password, or with the code in the email and `verifyOtp`.

## Another provider

GitHub, Discord, Microsoft and others run on an app the owner registers there. `exaspark auth-config set --own-app github=on` adds the method, and it stays off until the owner enters that app's client ID and secret in ExaSpark, under the project's services. Never ask for them in the chat. In the code this is the normal call:

```ts
await supabase.auth.signInWithOAuth({ provider: "github", options: { redirectTo: `${location.origin}/auth/callback` } });
```

## Who is calling, on the server

A browser session is not a cookie the server can see. Send the access token and check it there:

```ts
// in the browser
const { data } = await supabase.auth.getSession();
await fetch("/api/orders", { method: "POST", headers: { Authorization: `Bearer ${data.session?.access_token}` }, body });

// app/api/orders/route.ts
import { createClient } from "@supabase/supabase-js";

export async function POST(request: Request) {
  const token = request.headers.get("authorization")?.replace(/^Bearer /u, "") ?? "";
  const supabase = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_ANON_KEY!, {
    auth: { persistSession: false, autoRefreshToken: false },
    global: { headers: { Authorization: `Bearer ${token}` } },
  });
  const { data: { user } } = await supabase.auth.getUser(token);
  if (!user) return Response.json({ error: "Sign in first." }, { status: 401 });
  // Queries through this client run as that person, so row-level security applies.
}
```

Never trust a user ID that comes in the request body.
