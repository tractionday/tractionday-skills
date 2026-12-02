---
name: publish-on-tractionday
description: Publishes and manages a product's listing on traction.day, the daily public leaderboard where products climb by reporting real signups and purchases, through the tractionday MCP tools. Covers a private draft, the permanent slug, images and the logo, a preview the owner must explicitly approve before anything goes public, edits to a live listing, the hand-off to event reporting, and the listing's standing. Use when the user wants to list, launch, publish or submit a product on traction.day, add images or a logo to a listing, change a live listing, or check how it ranks.
---

# Publish on traction.day

traction.day is a daily public leaderboard where products climb by reporting real signups and purchases. Every tool is named `tractionday_<action>`. With no `tractionday_` tools at all, traction.day isn't connected: point the owner to https://traction.day/mcp-server (Markdown: https://traction.day/mcp-server.md) to add the server, `https://traction.day/mcp`, to their AI tool, or they can list the product themselves at https://traction.day/products/new. If only a tool you need is missing, this connection wasn't granted that permission: ask the owner to reconnect and allow it (`tractionday_get_my_account` shows the account and its permissions). `tractionday_get_rules` gives fair play and scoring.

Two rules hold throughout:

- **Nothing goes public without the owner's explicit approval of a preview.** Publishing a draft and changing a live listing each take two calls: a preview, then the same call with its `confirmationToken`. Show the owner the whole preview, wait for their explicit approval, and only then send the token. A token proves only that a preview was returned, not that the owner approved it.
- **Ask the owner before using any image,** whichever way you found it: the site's suggestions, a screenshot you took, anything else. An image the owner gives you, or names in their request, already has their answer.

Details live in three reference files, read only when their step comes up: [Images](references/images.md), [Editing](references/editing.md) and [Errors](references/errors.md). Over HTTP they are https://traction.day/skills/publish-on-tractionday/references/images.md, https://traction.day/skills/publish-on-tractionday/references/editing.md and https://traction.day/skills/publish-on-tractionday/references/errors.md.

## A new listing

1. **Read the requirements.** `tractionday_get_listing_requirements` gives the fields and their limits, the topics, which websites can be listed, the flow and the image rules.
2. **Start a private draft** with `tractionday_start_listing` and the website. Its `site` holds suggestions read from the site: its name, description, icon (`site.logo`) and share image (`site.image`), each image `accepted` or not, with the `reason`. Nothing from the site is saved unless you send it, so show the owner and send what they accept.
   - **The website must be the product's own domain** or a subdomain of it, not a page on a shared site (GitHub, an app store) or an app-hosting address (`name.vercel.app`), which answer `invalid_listing`. The owner can point a domain they own at the product.
   - A site the owner already listed answers `already_listed`: edit that listing instead.
   - `draft_limit_reached` (10 open drafts) is a cap, not a rate limit: publish a draft, or delete one the owner no longer needs with `tractionday_delete_draft`.
3. **Fill it in** with `tractionday_update_draft`: the name and a one-sentence pitch (`tagline`) are required, plus any description, offer (`promotion`), video link and topics the owner wants. Omitted fields keep their values, and `null` clears an optional text.
4. **Agree the slug with the owner** and set it with `tractionday_update_draft`. It becomes the permanent link `https://traction.day/products/<slug>` and never changes. Left unset, publishing makes it from the domain (`acme.com` gives `acme`, then `acme-com`; `defaultSlug` in the requirements has the whole rule) and never adds a number: if both are taken, the draft warns `slug_taken`.
5. **Add images and a logo,** after asking the owner, with `tractionday_prepare_listing_image`: `sourceUrl` for a public `https://` address, or none for an upload link for a local file. A draft with no images warns `no_images`, with `hints`: push back gently. See [Images](references/images.md).
6. **Preview.** Call `tractionday_publish_draft` with the `draftId` and no token. Nothing changes. The answer is one of:
   - `needs_confirmation`: `listing` is exactly what goes public, with full URLs (`listing.slugChosen` is false when publishing will pick the slug), with the `warnings`, the `sideEffects` and a `confirmationToken` valid for 15 minutes.
   - `incomplete`, with the `missing` fields: fill them in, then preview again.
   - `needs_changes`, with `reasons` (`slug_taken`, `site_not_allowed`), each saying what to change: settle them with the owner, then preview again. If the site is already listed, it may be the owner's own old listing: point them to its claim link or to support.
7. **Show the owner the whole preview and its side effects, and wait for their explicit approval.** Publishing puts the listing on today's public board at once, at 0 points.
8. **Publish.** Only once they approve, call `tractionday_publish_draft` again with the same `draftId` and the `confirmationToken`. It answers `published`, with `productUrl`, `editUrl`, `integrationUrl` and `nextSteps`.

`confirmation_invalid` means the draft changed after the preview or the token expired: preview again and show the owner the new preview. If a publish result is uncertain (a timeout, say), call again with the same `draftId`: a published draft always answers `published`, or `listing_closed` once that listing is deleted or taken down.

**Drafts** are private: only these tools show them, not the website. `tractionday_list_my_drafts` lists them, most recently changed first, so you can resume one; `tractionday_get_draft` reads one. A draft nobody changes for 30 days is deleted.

## Editing a live listing

`tractionday_update_listing` changes a listing, images included, in the same two calls: a preview with the `slug` and only the requested `changes`, the owner's explicit approval, then the same `changes` with its `confirmationToken`. Stage a new image or logo first with `tractionday_prepare_listing_image` and the `slug`. See [Editing](references/editing.md). The owner can also change anything in the web editor at the listing's `editUrl`.

## After publishing

A new listing is on the board at 0 points. Offer the owner the `published` answer's two `nextSteps`, in this order, say what each earns them, and do neither without their agreement. Never promise a rank: where a listing lands depends on every other product that day too. A listing hidden since it was published earns no points from either, so its answer has no `nextSteps`, and `next` says why.

1. **The badge first, because it's free.** It earns 10 points every UTC day traction.day finds it on the listing's website. If you can edit the site, offer to add it, in the HTML the server sends for that address exactly, visible without JavaScript; otherwise give the owner its `html` and the page it goes on (`pageUrl`). Then `tractionday_verify_badge` checks it and awards today's points at once.
2. **Then event reporting, which is how the listing climbs.** Without it, the listing earns only badge points. Reported from the product's server, each signup adds 1 point (1 credit, 1¢) and each purchase 3 points (3 credits, 3¢). Ask the owner to integrate first: the `integrate-with-tractionday` skill (`skillUrl`, https://traction.day/skills/integrate-with-tractionday/SKILL.md) takes the agent working in the product's code through the key, the events and a test event, which is free and needs no credits. Real events need credits (`insufficient_credits`, 402, otherwise), so once the test passes, give the owner `topUpUrl` (also from `tractionday_get_my_credit_balance`) for the smallest pack, $5 for 500 credits (500 signups or 166 purchases), or more. They pay on that page; you can't.

**Keys.** With the owner's agreement, `tractionday_create_api_key` adds a key and returns it once. It belongs in the server's environment or secret store, never in code, a repository, browser code or another chat message; the `integrate-with-tractionday` skill covers installing it, with the owner pasting it into their host's settings. `tractionday_regenerate_api_key` replaces every key, only when the owner asks to replace a leaked or lost key, and `tractionday_get_integration` shows the setup. The key tools need `keys:manage`: if connecting the app again doesn't offer it, the owner must remove the app (the connector) from the assistant and add it again.

## Errors and limits

An error has a code and, where it helps, a message with the next step. **A rate limit means stop and wait:** HTTP 429, `rate_limited`, `listing_limit_reached`, a message saying "Retry after …", or an OAuth `temporarily_unavailable` error. Don't retry in a loop: tell the owner when it will work again. See [Errors](references/errors.md).

## Standings

For performance, use `tractionday_get_product_performance` with the listing's slug, and `tractionday_get_standings` for the board on a UTC day.
