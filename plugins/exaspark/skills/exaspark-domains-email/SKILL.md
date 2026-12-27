---
name: exaspark-domains-email
description: Give a site on ExaSpark its own address and its own sender. Covers connecting a domain the user owns with DNS records and SSL, changing the exaspark.app address, and sending sign-in emails from the user's domain and under their name. Use for a custom domain, www or a root domain, DNS, CNAME, a certificate that is not ready, a nicer site address, the sender of sign-in emails, or when emails do not arrive or land in spam.
---

# Domains and email

The live site answers at `<name>.exaspark.app` from its first publish. The user can put one domain of their own in front of it, and send its sign-in emails from a domain. DNS records are set where the domain is managed, usually by the user. Your part is to hand them exact records, and to check until they work.

## Connect a domain

The site has to be published, and the plan has to include custom domains.

1. Add it. `example.com` and `www.example.com` lead to the same result: the site lives at `www.example.com`, and the root sends its visitors there. Another name, such as `app.example.com`, stands alone.

   ```sh
   exaspark domains add example.com --json
   ```

2. Give the user every entry of `domain.records` as a table of type, name and value, exactly as it is. `required: true` marks what the site needs. The `A` record makes the root work too. The `TXT` record proves the domain before the others change.

3. Check, and check again. DNS takes minutes, sometimes hours.

   ```sh
   exaspark domains verify www.example.com --json
   ```

   It is done when `status` is `active` and the page opens with `https://`. Until then `lastError` says what is missing. The root has a `status` of its own in `apex`.

**A domain that already serves a site** is out for some minutes: the certificate is made only when the `CNAME` points here. Set the `TXT` record first, change the `CNAME` at a quiet hour, and check until `status` is `active`.

From then on the exaspark.app address sends its visitors to the domain. `exaspark domains mode active` lets both answer instead. Sign-in follows the domain by itself.

A project has one custom domain. To change it, `exaspark domains remove <host>` and add the new one. The site stops answering at the old one at once.

## Change the exaspark.app address

```sh
exaspark address suggest --name "Harbor Coffee"
exaspark address set harbor-coffee
```

The old address sends its visitors on for 15 days. Then anybody can take it, unless it is one of the `spk-…` addresses ExaSpark makes itself. If people already use the site, make sure the user wants this.

## Send sign-in emails as the user's brand

Codes, confirmations and password resets work from the start and come from ExaSpark. With a paid plan they can come from the user's domain:

1. Add the domain and hand over its records. They are other records than the website's, and both sets live side by side.

   ```sh
   exaspark email domain add example.com --json
   ```

2. Check it until its `status` is `verified`.

   ```sh
   exaspark email domain verify <domainId> --json
   ```

3. Turn it on, and send yourself one. The emails then come from `noreply@example.com`, under the name you give. A test goes to the account's own address only. **The previews and the live site each have their own sender**, and the live one is `--env production`.

   ```sh
   exaspark email set --domain <domainId> --sender "Harbor Coffee" --reply-to hello@example.com --enabled on --env production
   exaspark email test --env production
   exaspark email messages --env production
   ```

In `email messages`, `deliveryStatus` says whether an email was `delivered`, `delayed`, `bounced` or `complained`. While it is empty the email was only handed over, and with the `status` `failed` or `expired` not even that. `exaspark email status` shows the sender in use and how much of the plan's allowance is left.

Other emails, such as a booking confirmation or a newsletter, are not part of this. For those, an Edge Function calls the user's mail service with a key kept in `exaspark secrets` (`exaspark-backend`).

## When it fails

| What you see | What to do |
|---|---|
| `project_not_published` | Publish the site first (`exaspark-launch`) |
| `custom_domain_requires_plan`, `email_plan_upgrade_required` | The plan does not include it. Show the user the address in `next` |
| `email_domain_limit` | The plan includes no sending domain, or no further one. The user can choose another plan in ExaSpark |
| `custom_domain_exists` | The project has a domain already. Remove it only if the user wants another |
| `custom_domain_taken` | Another project uses it. It has to be removed there first |
| The check never succeeds | Look the record up: `dig +short CNAME www.example.com`. Usual causes: the DNS provider added the domain twice (`www.example.com.example.com`), or an older record with the same name is still there |
| The domain works, the root does not | The `A` record is missing, or the root has another `A` record or an `AAAA` record. It may only have the one from `records` |
| The browser warns about the certificate | It is made after the records are right. Look at `certificateStatus`, and give it some minutes |
| `email_domain_not_verified` | Choose a domain whose `status` is `verified` before `--enabled on` |
| An email did not arrive | `exaspark email messages --env production`. `suppressed` and `bounced` mean the address takes no mail. An email that is not in the list was never asked for, or refused: the address had bounced before, or the allowance in `exaspark email status` is used up. `exaspark logs --service auth --env production --since 1d` shows who tried to sign up |
| Emails land in spam | Send from the user's own domain with all its records in place, and use a reply address that exists |

## Without a terminal

`domain_add`, `domain_verify`, `domain_mode_update`, `address_suggest`, `site_address_update`, `email_get`, `email_domain_add`, `email_domain_verify`, `email_settings_update`, `email_test_send` and `email_messages_list` do the same. Adding or checking a sending domain answers with its ID only, and `email_get` has its records and status.

Next: `exaspark-analytics-ops` shows who comes to the new address.

Every command of this skill: [references/commands.md](references/commands.md).
