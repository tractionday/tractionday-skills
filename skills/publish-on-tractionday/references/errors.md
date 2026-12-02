# Errors and rate limits

An error has a code and, where it helps, a message that says what to do. Over MCP its text reads `<code>: <message>`, or just the code. Describe to the owner which steps actually succeeded.

## Error codes

- **Fix the input and try again:** `invalid_arguments` names each refused argument and why, `invalid_listing` says what to change in a field (a website that isn't the product's own domain included), and `image_refused` says what file to send.
- **Not found:** `draft_not_found` (`tractionday_list_my_drafts` shows the drafts) and `product_not_found` (`tractionday_list_my_products` shows the listings).
- **Not allowed:** `forbidden` names the permission the connection lacks. Adding a file to a draft needs the publishing permission, and staging one for a live listing the editing permission. The owner grants it by connecting the app again. If the consent page doesn't offer it, as for `keys:manage` on a connection made before that permission existed, the owner removes the app (the connector) from the assistant and adds it again. An upload link stops working once the owner disconnects the app, even if they connect it again (`ticket_revoked`): ask for a new one.
- **Conflicts (409):** `already_listed`, `draft_exists` (another draft holds that website), `draft_limit_reached`, `gallery_full`, `too_many_staged` (the draft or listing has its 20 files from the last 8 days), `upload_in_progress` (the same upload is still being stored), `too_many_keys` (the listing has its 5 live keys), `confirmation_invalid`, `stale` and `listing_closed`. Each message says the next step.

## Rate limits

**A rate limit means stop and wait:** HTTP 429, the code `rate_limited` or `listing_limit_reached`, an error whose message says "Retry after N seconds." or "Retry after N minutes.", or an OAuth `temporarily_unavailable` error. Don't retry in a loop. Tell the owner when it will work again: the "Retry after" sentence says when.

- `listing_limit_reached` means the account has published its limit of listings in any 24 hours (`limits.listingsPerOwnerPerDay`, 20); it works again once the earliest of those listings is a day old.
- `draft_limit_reached` is not a rate limit: the account has its 10 open drafts, so waiting doesn't help. Publish a draft, or delete one the owner no longer needs with `tractionday_delete_draft`, then start again.
