# Editing a live listing

Find the listing with `tractionday_list_my_products` and read it with `tractionday_get_my_listing`, which gives its `images` (in display order) and `logo`, each with its `id`. The slug never changes. `tractionday_update_listing` works in two calls, as publishing does:

1. **Preview.** Call it with the `slug` and only the requested `changes`, and no token. Nothing changes.
   - `changes` takes any listing field. `images` is the complete gallery in display order, by id: reorder the ids, leave one out to delete that image, or add the id of an image staged for this listing. `logo` is an id, or `null` to remove it.
   - A new `url` must be the product's own domain or a subdomain of it, as for a new listing, or the answer is `invalid_listing`. The listing's current website always stays allowed, so other changes to a listing kept from before that rule still work.
   - To add an image or a new logo, first stage it with `tractionday_prepare_listing_image` and the listing's `slug`, after asking the owner, then name its id. A staged file changes nothing public until an edit that names it is confirmed, and one no confirmed edit uses within 7 days can be deleted.
   - The answer, `needs_confirmation`, gives each field before and after, the gallery and logo before and after as URLs with their `effects` in plain sentences (such as "Image 2 is deleted."), the `sideEffects`, and a `confirmationToken` valid for 15 minutes.
2. **Show the owner the whole preview, its effects and side effects, and wait for their explicit approval.** An active listing's changes go public at once. A file the edit replaces or deletes stays reachable for about a week, longer if more images or logos are added to the listing, then is deleted.
3. **Confirm.** Only once they approve, call it again with the same `slug` and `changes` and the `confirmationToken`. It applies everything at once and answers `updated` with the listing.

Changes other than the previewed ones answer `confirmation_invalid`, and so does an expired token: preview again. If the listing changed after the preview (in the web editor, say), the answer is `stale`: preview again and show the owner the new preview. A confirmation sent again after it applied answers `already_applied` with the listing.

The owner can also change anything, images included, in the web editor at the listing's `editUrl`, signed in, at any time.
