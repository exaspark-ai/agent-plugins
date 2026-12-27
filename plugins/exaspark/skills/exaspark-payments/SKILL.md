---
name: exaspark-payments
description: Sell something from a site or app on ExaSpark with Stripe, in test mode first and then for real. Covers products, prices, subscriptions, free trials, checkout, a cart, paywalls, the billing portal and what was sold. Use when the user wants to take payments, charge for the app, add a pricing page, lock features for paying users or see sales, and when customers cannot pay or paid and got nothing.
---

# Take payments

Payments run on the owner's own Stripe account, and the money goes there. ExaSpark holds the connection, so there are no Stripe keys to ask for, no webhooks to write and no payment tables to make. Test mode works at once. Real payments need a published site, the Plus plan or a higher one, and the owner's approval at Stripe.

## Set up the test shop

```sh
exaspark payments status --json
exaspark payments connect --mode test
exaspark backend enable     # subscriptions and entitlements need it; where there is one, nothing changes
exaspark payments products create --name "Pro" --description "Unlimited projects" \
  --amount 1900 --currency usd --interval month --trial-days 14 --entitlement pro
exaspark payments products list --json
```

- `--amount` counts the smallest unit: 1900 is $19.00, and 1900 in `jpy` is ¥1,900. Ask the user for the price. Do not invent one.
- Without `--interval` it is sold once.
- `--trial-days` is for subscriptions. It allows a free trial, which asks for no card. Only a checkout that asks for the trial starts one, and any other charges at once: see [A free trial](references/app-code.md#a-free-trial).
- `--entitlement` names what the purchase unlocks. The code asks for that name and never for a product or a price.
- An amount never changes. Create the new price, then turn the old one off: `exaspark payments prices update <priceId> --active off`. People who already subscribed keep theirs.

## Build it

People sign in before they buy a subscription or anything with an entitlement, so build the sign-in first (`exaspark-backend`). Then follow [references/app-code.md](references/app-code.md): the starter's parts, or the few files another Next.js site needs, a phone app, free trials, and a database rule for what only paying users may read.

Three rules decide whether it holds:

1. **The entitlement on the server is the only proof of payment.** Not the page people return to, and not anything the browser stores.
2. **No price ID in the code.** Test and live have different ones. Show the products the API returns, with their names, amounts and trials.
3. **Payments exist only on ExaSpark.** On this computer the calls answer `payments_not_configured`, and the starter's `getMyPaymentState()` says `configured: false`. Show that state properly, and try the purchase on a preview.

## Try it

1. Run the migration on the development database, as step 3 in `exaspark-backend` shows. Then `exaspark push` and `exaspark preview deploy --artifact <artifactId>`.
2. Open the preview, sign in as a customer and buy with card `4242 4242 4242 4242`, any later date and any code. A free trial asks for no card.
3. See that the feature opens, that it stays closed for visitors and for people who did not pay, and that the sale is in `exaspark payments transactions`. The start of a trial stands there with the amount 0. `exaspark payments subscriptions` shows who is on one.

`exaspark payments checkout-test --price <priceId>` opens a checkout that nobody has to sign in for. It takes only a price that is sold once and has no entitlement, and it needs a preview or a live site to come back to. Buy everything else on the preview, signed in.

## Take real money

Only when the user asks for it.

1. The site is published (`exaspark-launch`). The publish that makes the live backend copies development's accounts with everything they bought, so whoever paid with a test card stays unlocked on the live site. Before that publish, the owner deletes those accounts on the project's **Users** page. If the site is live already, leave it as it is until step 4. The version that asks for payment would lock people out while there is nothing they can buy.
2. `exaspark payments connect --mode live --json` exits 3 with a `url`. Show it to the owner: they approve at Stripe. Then `exaspark payments status --json` says `connected` under `live`. If it does not, `lastAuthorizationFailure` says why.
3. The live shop starts empty. Create each product again with `--mode live`. A price the owner already has in their Stripe account comes over with `exaspark payments prices import <stripePriceId> --mode live --entitlement pro`, but without a free trial. Set that with `exaspark payments prices update <priceId> --mode live --trial-days 14`.
4. Publish the version that asks for payment. A site gets the live connection only when it is published, so do this even if nothing changed. `publishRequired` stays true until then.
5. `exaspark payments transactions --mode live` and `exaspark payments subscriptions --mode live` show what comes in.

With a free trial, ask the owner to turn on Stripe's reminder before it ends: "Subscriptions and emails" in the Stripe dashboard, then "Manage free trial messaging".

Refunds, cancelling a subscription for a customer, payouts and disputes are done by the owner in Stripe. Customers cancel by themselves in the billing portal, and keep what they paid for until that time is over. A Stripe account that already has a customer portal keeps its own settings. There the owner has to allow cancelling and changing the card, under Settings, Billing, Customer portal.

## When it fails

| What you see | What to do |
|---|---|
| `payments_not_configured` on a preview | `exaspark payments connect --mode test`, then deploy the preview again |
| `payments_not_configured` on the live site | Live is not connected, or was connected after the last publish. `exaspark payments status`, then publish |
| The live pricing page is empty | The products exist in test mode only. Create them with `--mode live` |
| `payment_data_service_required` | A subscription or an entitlement needs the backend. For the test shop, `exaspark backend enable` makes it. For the live one, publish the site once more as it is |
| 404 or 405 without a `code` from the site's own payment route | The route file is missing, or exports only one of `GET` and `POST` |
| `payment_customer_not_found` | This person has bought nothing here, so they have no billing page. Show them the offer |
| Paid, and still locked | The price has no `--entitlement`, or another than the code asks for. Or they are signed in with another account than the one that paid |
| Charged at once, though a free trial was promised | The checkout did not ask for the trial: `trial: true`, or `trial` on the starter's button |
| `payment_trial_already_used`, `payment_trial_not_offered` | Offer the plain subscription. A trial is for a person's first subscription only. If nobody gets one, the price has none, or the next row applies |
| `payment_portal_cannot_add_card` | Nothing was changed. The owner has to let customers change their card in Stripe's customer portal settings. Then set the trial again |
| People who did not pay can still read it | An older policy lets them. Policies add up, so the migration has to drop that one |
| A subscriber is locked out | The last payment failed. They change the card in the billing portal. After a trial that ended without a card they subscribe again |
| `payment_stripe_permission_denied` | The connection to Stripe lacks a right. The owner connects again |
| A migration fails on `spk_payment_entitlements` | The live backend is older than the shop, and gets that table with the first live product. Use the function in `references/app-code.md` |
| `live_stripe_requires_plan` | Real payments need another plan. Show the user the address in `next` |

Digital goods inside an app from Google Play have to use Google's own billing. See `exaspark-mobile`.

## Without a terminal

`payments_get`, `payments_test_connect`, `product_create`, `price_create`, `price_update`, `test_checkout_create`, `transactions_list` and `subscriptions_list` do the same. `payments_live_connect` answers with the address for the owner. The connection may leave them out: they are in the tool group `payments`, and `https://builder.exaspark.ai/mcp/all` has every group.

Next: `exaspark-launch` publishes the shop, and `exaspark-analytics-ops` shows revenue and where buyers give up.

Every command of this skill: [references/commands.md](references/commands.md).
