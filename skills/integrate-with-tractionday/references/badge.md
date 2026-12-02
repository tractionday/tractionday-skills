# The badge

The badge is a link to the listing's traction.day page, with an image in it. It earns 10 points every UTC day traction.day finds it on the page at the listing's website address. Its HTML is `badge.html` from `tractionday_get_integration`, and it is on the listing's edit page too (`https://traction.day/products/<slug>/edit`). For a listing whose slug is `acme`, it is:

```text
<a href="https://traction.day/products/acme">
  <img src="https://traction.day/listed-badge.svg" alt="Listed on traction.day" width="176" height="50">
</a>
```

## Add it

Add it, unchanged, to the page at `badge.pageUrl`: the listing's website address exactly, often the home page. A footer is fine.

- It must be in the HTML the server sends for that address (server-rendered or static), not added by JavaScript in the browser.
- Keep the `href` and the `src` exactly, as a plain `<img>` with no `srcset`. An image component that rewrites the `src` (such as `next/image`) hides it from the check. In JSX, keep the same attributes.
- It must be visible: not inside `<head>`, `<noscript>`, `<template>`, `<picture>`, `<svg>`, `<iframe>` or `<dialog>`, and not hidden (`hidden`, `aria-hidden="true"`, `inert`, `display: none`, or a zero width or height). On a very long page, put it near the top of the HTML.
- The address must open publicly, with no redirect and no sign-in, and answer with HTML.

## Check it

Deploy it, then check it. `tractionday_verify_badge` with the slug reads the page now and, when the badge is there, awards today's points at once. Without a connection, the owner selects "Verify badge" on the listing's edit page. The answer is one of:

- `awarded`, with the `points`;
- `already_awarded`: today's are on the board already;
- `missing`: the page has no linked badge, so check the rules above;
- `unreadable`: the address didn't answer with a readable HTML page.

It needs an active listing and shares the limit on reading websites, 200 an hour per account. After that, traction.day checks the page every UTC day by itself.
