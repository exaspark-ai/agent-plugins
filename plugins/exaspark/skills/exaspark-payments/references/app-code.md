# Payments in the app's code

The site's server talks to ExaSpark's payment API with a credential that only previews and the live site have. The browser talks to the site's server. That needs a website with server code, so Next.js. A static site cannot keep the credential.

- [With the starter](#with-the-starter)
- [In another Next.js site](#in-another-nextjs-site)
- [In a phone app](#in-a-phone-app)
- [A free trial](#a-free-trial)
- [What the API answers](#what-the-api-answers)
- [What only paying users may read](#what-only-paying-users-may-read)

## With the starter

Add one file. The rest is in `lib/payments.ts` and `components/payments.tsx`.

```ts
// app/api/spk/payments/[...paymentPath]/route.ts
export { paymentRuntimeGET as GET, paymentRuntimePOST as POST } from "@/lib/payment-runtime-route";
```

`listPaymentProducts()`, `createCheckout({ priceId })`, `getMyPaymentState()` and `createCustomerPortal()` are the calls. The components make them for you:

```tsx
<CheckoutButton priceId={price.id} successPath="/welcome" cancelPath="/pricing">Subscribe</CheckoutButton>
<BillingPortalButton returnPath="/account">Manage or cancel</BillingPortalButton>
<SubscriptionGate entitlementKey="pro" loading={<Waiting />} fallback={<Offer />}><Lessons /></SubscriptionGate>
```

- `SubscriptionGate` hides what is inside it and protects nothing. While a payment is on its way it shows the `fallback`, and after some 8 seconds it stops asking. So people who come back from paying need a page that waits.
- `LoginPage` takes `redirectTo`. Without it people land on the home page, and after `RegisterPage` they always do. Bring those who sign in to buy back to the offer.

## In another Next.js site

The server route passes a few known calls on and adds the credential:

```ts
// app/api/spk/payments/[...paymentPath]/route.ts
const ALLOWED = /^(?:products|checkout|portal|me|checkouts\/[A-Za-z0-9_-]+)$/u;

async function handle(request: Request, { params }: { params: Promise<{ paymentPath: string[] }> }) {
  const path = (await params).paymentPath.join("/");
  if (!ALLOWED.test(path)) return Response.json({ error: { code: "not_found", message: "Not found" } }, { status: 404 });
  const { SPK_PAYMENT_RUNTIME_API_URL: base, SPK_PAYMENT_RUNTIME_CREDENTIAL: credential } = process.env;
  if (!base || !credential) {
    return Response.json({ error: { code: "payments_not_configured", message: "Payments are not available here." } }, { status: 404 });
  }
  const headers = new Headers({ authorization: `Bearer ${credential}`, accept: "application/json" });
  for (const name of ["x-spk-supabase-access-token", "idempotency-key"]) {
    const value = request.headers.get(name);
    if (value) headers.set(name, value);
  }
  const body = request.method === "POST" ? await request.text() : undefined;
  if (body) headers.set("content-type", "application/json");
  try {
    const answer = await fetch(`${base.replace(/\/$/u, "")}/${path}`, {
      method: request.method, headers, body, cache: "no-store", signal: AbortSignal.timeout(15_000),
    });
    return new Response(answer.body, { status: answer.status, headers: { "content-type": "application/json", "cache-control": "no-store" } });
  } catch {
    return Response.json({ error: { code: "payments_unavailable", message: "Payments are not available right now." } }, { status: 503 });
  }
}

export { handle as GET, handle as POST };
```

The browser adds who is buying:

```ts
export async function payments<T>(path: string, body?: unknown): Promise<T> {
  const { data } = await getSupabase().auth.getSession();
  const headers = new Headers(data.session ? { "x-spk-supabase-access-token": data.session.access_token } : {});
  if (body) {
    headers.set("content-type", "application/json");
    headers.set("idempotency-key", crypto.randomUUID());
  }
  const response = await fetch(`/api/spk/payments/${path}`, {
    method: body ? "POST" : "GET", headers, body: body ? JSON.stringify(body) : undefined,
  });
  const answer = await response.json().catch(() => ({}));
  if (!response.ok) {
    // Some refusals carry the reason inside `error`, others beside it.
    const { code, message } = answer.error?.message ? answer.error : answer;
    throw Object.assign(new Error(message ?? "Payments are not available."), { code });
  }
  return answer.data ?? answer;
}

// Turn the button off while this runs, or a second click opens a second checkout.
const { checkoutUrl } = await payments<{ checkoutUrl: string }>("checkout", { priceId, successPath: "/welcome", cancelPath: "/pricing" });
location.assign(checkoutUrl);
```

## In a phone app

An Expo app asks ExaSpark directly and needs no route. In the starter it is all in `lib/payments.ts`: `products()`, `priceLabel(price)`, `visitPayment("checkout", price.id)` right in the handler of the button, `useOwnership()` for what the person has, and `visitPayment("portal")`. Free trials exist on websites only. Digital goods in an app from Google Play need Google's own billing instead: see `exaspark-mobile`.

## A free trial

`--trial-days` only allows a trial. The checkout has to ask for it, or the customer is charged at once:

```tsx
<CheckoutButton priceId={price.id} trial onError={(error) => {
  const isRefused = error instanceof PaymentError && ["payment_trial_already_used", "payment_trial_not_offered"].includes(error.code ?? "");
  if (isRefused) setTrialOffered(false); // Then show the plain subscription.
  return isRefused;
}}>Start {price.trialDays} days free</CheckoutButton>
```

Without the starter, send `trial: true` beside the `priceId`.

- Offer it only for a price with `trialDays` above 0 and to somebody who is signed in, and write beside the button what it costs afterwards. A trial is for a person's first subscription. ExaSpark knows who had one, so let it decide.
- Nobody has given a card yet. Without one the subscription ends together with the trial. So while a subscription in `me` is `trialing` and its `hasPaymentMethod` is `false`, show the day in `trialEnd` and the button to the billing portal, where the card goes in. `null` means that it is not known yet: show nothing then.

## What the API answers

Every answer is inside `data`. A refusal is `{"code", "message", "error": "<the message again>"}` or `{"error": {"code", "message"}}`. Read both, as the function above does.

| Call | Send | Get |
|---|---|---|
| `GET products` | | `items[]`: `id`, `name`, `description`, `prices[]` with `id`, `unitAmount`, `currency`, `recurringInterval`, `recurringIntervalCount` (3 with `month` is every three months), `trialDays`, `entitlementKey`, `active` |
| `POST checkout` | The header `Idempotency-Key`, new for each purchase. `priceId`, or `items[]` of `priceId` and `quantity`; `trial: true` for the price's free trial; `successPath`, `cancelPath` | `id`, `checkoutUrl`, `status` |
| `GET checkouts/<session_id>` | The `session_id` in the address that people come back to | The same checkout, with `status` and `paymentStatus` |
| `GET me` | | `authenticated`, `entitlements[]` with `entitlementKey`, `active`, `expiresAt`, and `subscriptions[]` with `status`, `priceId`, `currentPeriodEnd`, `cancelAtPeriodEnd`, `trialEnd`, `hasPaymentMethod` |
| `POST portal` | `returnPath` | `url` of the customer's own billing page: invoices, card, cancelling |

- A cart is one checkout of up to 100 one-time prices in one currency. A subscription is bought by itself. Never send an amount: Stripe charges what the price says.
- After paying, the visitor lands on `successPath`. The entitlement follows a moment later, so ask `me` every second or two for up to half a minute, with a waiting message, before you say that something is wrong.
- `active` alone says whether an entitlement is open. `expiresAt` moves on only when Stripe reports the next payment, so a check against it locks people out who have paid.
- An entitlement is open during a trial and while the subscription is paid. After cancelling it stays open until the paid time is over. It closes when a payment fails, when a trial ends without a card, and when something that was bought once is refunded in full.
- Nothing stops people from subscribing twice, and then both are charged. Show the billing portal in place of the offer to anyone with a subscription that is `trialing`, `active`, `past_due`, `unpaid` or `paused`. The entitlement alone does not tell: it is closed while a payment is overdue.

## What only paying users may read

Hiding a button protects nothing. Put the rule in the database, in a migration. Here some lessons are free and the others are for members:

```sql
create function public.has_paid(wanted text) returns boolean
language plpgsql stable set search_path = '' as $$
begin
  -- ExaSpark makes this table with the first product, so a live database older than the shop lacks it.
  if to_regclass('public.spk_payment_entitlements') is null then
    return false;
  end if;
  return exists (
    select 1 from public.spk_payment_entitlements
    where user_id = (select auth.uid()) and entitlement_key = wanted and active
  );
end $$;

-- Policies add up. While an older one lets everybody read, the new ones protect nothing. This finds them:
-- exaspark db query "select policyname, cmd, roles, qual from pg_policies where tablename = 'lessons'"
drop policy "Everyone reads the lessons" on public.lessons;

create policy "Visitors read the free lessons" on public.lessons
  for select to anon using (not members_only);
create policy "Members read all lessons" on public.lessons
  for select to authenticated using (not members_only or (select public.has_paid('pro')));
```

- A row that a policy refuses is missing from the answer, and there is no error. So a page must not wait for it forever, and the list no longer shows what people could pay for. Keep the titles where everybody may read them: in a table of their own, or behind a function that returns nothing else.
- From the moment this is published, what was free until then is closed to everybody who has not paid. Say so to the user before you publish.

A policy that names `spk_payment_entitlements` itself works in development and can stop a publish: a live database older than the shop gets that table only with the first live product.

ExaSpark keeps `spk_payment_products`, `spk_payment_prices`, `spk_payment_orders`, `spk_payment_subscriptions` and `spk_payment_entitlements` up to date from Stripe. People can read their own rows. Never write to these tables or change them in a migration.
