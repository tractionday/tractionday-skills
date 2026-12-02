---
name: integrate-with-tractionday
description: Sets up a product listed on traction.day to earn leaderboard points from its own code, with the owner's agreement. Covers the website badge and its check, an API key kept in the server's environment, signup and purchase events reported from the server through the events API, a free test event, and credits. Use when the user wants to report signups and purchases to traction.day, add the traction.day badge to a site, set up, store or replace the events API key, or integrate a product after publishing it on traction.day.
---

# Integrate with traction.day

traction.day is a daily public leaderboard where products climb by reporting real signups and purchases. The board resets at 00:00 UTC. This guide is for the agent working in the product's code once the owner has listed it; the `publish-on-tractionday` skill (https://traction.day/skills/publish-on-tractionday/SKILL.md) covers publishing. It works with or without a traction.day connection: the tools named `tractionday_<action>` need one, and each step says what to do without.

**Nothing here happens without the owner's agreement.** Tell them what each step earns them and let them decide. Never promise a rank: where a listing lands depends on every other product that day too.

Details live in two reference files, read only when their step comes up: [Badge](references/badge.md) and [Events API](references/events-api.md). Over HTTP they are https://traction.day/skills/integrate-with-tractionday/references/badge.md and https://traction.day/skills/integrate-with-tractionday/references/events-api.md.

## Why it helps the owner

- **The badge is free.** It earns 10 points every UTC day traction.day finds it on the listing's website.
- **Event reporting is how a listing climbs.** Without it, the listing earns only badge points. Reported from the product's server, each signup adds 1 point (1 credit, 1¢) and each purchase 3 points (3 credits, 3¢) on that UTC day's board.
- **The order:** the badge first, then events: the key, a test event (it's free), and only then credits.

## Before you start

- **The listing's slug,** from `tractionday_list_my_products` or the owner.
- **With a connection,** `tractionday_get_integration` with the slug shows how the listing is set up: its current `key` (never the key itself), the `badge`, the `prices` and the links, `integrationUrl` (the owner's Integration page) among them.
- **Without one,** the owner manages keys on their Integration page (https://traction.day/dashboard/integration, signed in), and finds the badge on the listing's edit page (`https://traction.day/products/<slug>/edit`).
- **A hidden listing** earns nothing until the owner makes it active again: the events API refuses its keys (`401` `invalid_api_key`, test events included), and the badge is checked only on an active listing.

## 1. The badge

Add `badge.html`, unchanged, to the page at `badge.pageUrl`: the listing's website address exactly. It must be in the HTML the server sends for that address, not added by JavaScript in the browser, and visible. Deploy it, then check it with `tractionday_verify_badge`, which reads the page and awards today's points at once; without a connection, the owner selects "Verify badge" on the listing's edit page. [Badge](references/badge.md) gives the HTML, what hides it from the check, and each answer.

## 2. The API key

A key lets the product's server report events, which spend the owner's credits. traction.day keeps only its hash, so a key is shown once, when it is made, and can never be read back.

- **With a connection:** if the owner still has the current key (installed on the server, say), use it. Otherwise, with the owner's agreement, `tractionday_create_api_key` adds a key and returns it once, as `key`; keys already installed keep working. A listing has at most 5 live keys, and past that the answer is `too_many_keys`.
- **Replace keys only when the owner asks to replace a leaked or lost key.** `tractionday_regenerate_api_key` revokes every key of the listing and returns one new key. Every installed key stops at once, so events fail until the new key is in place.
- Creating and replacing keys share a limit of 30 an hour per account.
- **A key outlives the connection:** it lives on the owner's server, so it keeps working after they disconnect the app, until they revoke it on the Integration page.
- **Without a connection,** the owner selects "Create key" on the Integration page and gives the key to the server themselves. "Regenerate key" on the listing's edit page replaces them all.
- **Permissions.** The key tools need `keys:manage`, which a connection made before it existed lacks: the tools are missing or answer `forbidden`. The owner connects the app again, and if the consent page doesn't offer it, they remove the app (the connector) from the assistant and add it again.

**Keep the key secret.** Anyone holding it can spend the owner's credits.

- Put it in the server's environment or secret store, as `TRACTIONDAY_API_KEY`, and read it from there, never in code, a repository, a committed file, browser or mobile app code, a log, or a chat message beyond the one result that returned it.
- The place is the hosting provider's environment variables or secret manager. Prefer having the owner paste the key into the provider's settings. Never pass it as a command-line argument, to a provider's CLI say: the shell's history keeps it.
- For a local run, an env file, only one git ignores. Before writing the key to it, check with `git check-ignore <file>`, which prints the file's path when git ignores it. If it prints nothing, add the file to `.gitignore` first.

## 3. Report events

`POST https://traction.day/api/v1/events` from the product's server only, with `Authorization: Bearer $TRACTIONDAY_API_KEY` and a JSON body of two fields: `type` (`"signup"`, `"purchase"` or `"test"`) and `eventId`, your own id for the event, prefixed with its kind (`user_8412`, `order_1093`) and unique within the product. Read [Events API](references/events-api.md), the full contract, before writing the code.

1. **Send a test event first** (`{"type":"test","eventId":"test_1"}`). It is free and needs no credits, and answers `200` `test_received` with the owner's balance.
2. **Then real ones,** each once, after it happened on the server (the account saved, the payment confirmed), never breaking the product's own flow. A retry with the same `eventId` is safe: it is never charged twice.

## 4. Credits

Real events are paid for with credits from the owner's wallet, at the prices above.

- `tractionday_get_my_credit_balance` (the `wallets:read` permission) gives the `balance`, whether the wallet is `frozen`, `eventPrices`, the `smallestPack` and the `topUpUrl`. Without a connection, a test event's answer gives the balance.
- Without enough credits, a real event answers `402` `insufficient_credits` and records nothing.
- **Once the test event passes,** give the owner the `topUpUrl` (https://traction.day/credits) for the smallest pack, $5 for 500 credits, which pays for 500 signups or 166 purchases, or more. They pay there, signed in: you can't pay for them.

## Errors from the tools

An error has a code and, where it helps, a message that says what to do; `forbidden` names the permission the connection lacks. `rate_limited` (429) means stop and wait: don't retry in a loop, and tell the owner when it will work again, as the message's "Retry after" sentence says.
