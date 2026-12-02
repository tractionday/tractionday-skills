# Images and the logo

Ask the owner before using any image you found yourself, such as the site's suggestions or a screenshot you took. An image the owner gives you, or names in their request, already has their answer. Then add it with `tractionday_prepare_listing_image`. Give the target, `draftId` for a draft or the `slug` of a live listing (one of the two), and the `kind`, `image` for the gallery or `logo`.

## Two ways to send a file

- **From a web address:** pass `sourceUrl`, the public `https://` address of the image file itself, one that opens in a browser without signing in. traction.day downloads it. With `sourceUrl`, every call adds a new file, so if a result is uncertain (a timeout, say), read the draft with `tractionday_get_draft`, or the listing with `tractionday_get_my_listing`, before sending it again.
- **From a file you hold locally,** such as a screenshot you took: omit `sourceUrl`. The answer (`status: "upload"`) is an upload link, `upload`. Within 15 minutes, run its `upload.example` curl command with your file's path in place of the example's file name. It sends the file as `multipart/form-data`, in one part named `file`, with the `Authorization` header given. Use exactly that header: it is the link's ticket, not your connection's token. Sending the same request again answers the same result and stores nothing more. An expired link answers `ticket_expired`, and a link given before the owner disconnected the app answers `ticket_revoked`, even after they connect it again: ask for a new one.

## What happens to the file

- **On a draft,** it applies at once (`status: "added"`, with the draft): an image goes to the end of the gallery, and a logo replaces the logo. A draft holds at most 5 images; a sixth answers `gallery_full`. Reorder the gallery or remove an image with `tractionday_update_draft`'s `images`, the complete gallery in display order by the ids `tractionday_get_draft` gives. The first is the main image.
- **For a live listing,** it is only `staged`: nothing public changes until the owner approves a `tractionday_update_listing` that names its id (see "Editing a live listing" in `SKILL.md`). Do that within 7 days: after that, a staged file no confirmed edit uses can be deleted.

Both answers give the file's `id` and `url`, so you can show the owner the image.

## The file rules

traction.day checks each file and strips its metadata, but never resizes, converts or re-encodes it, so send it ready:

- PNG or JPEG only, at most 4 MiB;
- an image 640 to 2560 px on its longest side. 1270 × 760 px works best; other shapes are cropped to fit;
- a logo 128 to 1024 px on its longest side, ideally square.

Save photos and screenshots as JPEG at about quality 85, which is usually well under 1 MB, and PNG only for transparency. `tractionday_get_listing_requirements` gives the same rules as `media`. A refused file answers `image_refused`, saying exactly what to send instead. An address that gives no usable image answers `image_unreachable`, with the reason.

## No image yet?

Push back gently: a listing with an image stands out on the board and on its page. A draft with no images warns `no_images`, with these `hints`. Offer them to the owner in this order, and use one only once they agree:

1. The site's own share image or icon, if `tractionday_start_listing` found them: pass its URL as `sourceUrl`.
2. A screenshot from your own browser, if you have one (Playwright, Puppeteer or a browser tool). Use a 1270 × 760 viewport at 2× scale for a 2540 × 1520 image, which fits the rules, save it as JPEG at about quality 85, and send it through the upload link.
3. Images the owner already has, such as product shots, app-store screenshots or a press kit: a public link, or a file path if you run locally.
4. Publish without one. traction.day then takes a screenshot of the site as the first image, when its screenshot service is available, and the owner can change images in the web editor at any time.

## Limits

Downloads from `sourceUrl` are limited to 60 an hour per account, and uploads to 300, with at most 3 of each running at once. Past a limit, the answer is `rate_limited`: stop, and tell the owner when it works again. A draft or listing takes at most 20 files from `tractionday_prepare_listing_image` in 8 days; past that, the answer is `too_many_staged`. Removing a file doesn't free a place: work with the files already added, or wait until the oldest is 8 days old.
