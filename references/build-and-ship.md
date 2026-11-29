# Build & ship the lookbook

The page is the easy part. Keep it a **single self-contained `index.html`** — inline CSS/JS, data
as a JS array, images hot-linked from source CDNs. No framework, no bundler, no build step. That
also means no relative asset paths, so GitHub Pages base-path breakage can't happen.

## Page skeleton

```html
<!doctype html><html lang="en"><head>
  <meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>…</title><meta name="description" content="…">
  <link rel="icon" href="data:image/svg+xml,%3Csvg…%3E">   <!-- inline emoji/SVG favicon, no file -->
  <!-- OG/Twitter tags → og.png (see below) -->
  <!-- personal-site chrome (optional): back-bar + comments + analytics. Keep all three:
       a page deployed without analytics.js reports nothing, and nothing looks wrong. -->
  <script src="https://drewhoover.com/embed/back-bar.js" async></script>
  <script src="https://drewhoover.com/embed/giscus.js" async></script>
  <script src="https://drewhoover.com/embed/analytics.js" async></script>
  <style> /* per-section theming lives here */ </style>
</head><body>
  <header class="masthead">
    <div class="kicker">   <!-- "A shopping lookbook" links to the skill; see below -->
      <a href="https://github.com/DrewHoo/shopping-lookbook" target="_blank" rel="noopener">A
      shopping lookbook</a> · …this page's own one-line framing…
    </div>
    …title, one-line sub, count pills, jump nav…
  </header>
  <div class="legend">…inclusion criteria + "prices as of <DATE>; listings expire" disclaimer…</div>
  <section id="bucketA">…intro paragraph…<div class="grid" data-bucket="A"></div>
     <div class="nearmiss" data-nearmiss="A">…labelled out-of-spec row…</div></section>
  <!-- repeat per bucket, each with its own mood theme -->
  <footer>…shops worth watching + non-commercial disclaimer + date…</footer>
  <div id="comments"></div>
  <div class="lb" id="lb"><span class="x">&times;</span><img id="lbimg"></div>
  <script>
    const SETS = [ /* {bucket,title,shop,price,profile/specs,note,imgs:[…],  and for non-primary
                       sources: via:"KeyCapUS", url:"…", shopUrl:"…"} */ ];
    const NEARMISS = [ /* {bucket,title,why,url,img} */ ];
    // render: build cards into each .grid; source-aware CTA:
    //   const via = s.via || '<PrimarySource>';  const url = s.url || buildUrl(s.id);
    //   ctaLabel = via==='<PrimarySource>' ? 'View on <PrimarySource>' : 'View at '+via;
    // thumbnails swap the main img; clicking main opens the lightbox (#lb).
    // count pills + per-section counts are computed from SETS so they never drift.
    // hide any filter chip whose tier count is 0 (a recuration can empty a tier).
    // NOT computable: meta/OG description counts — grep the <head> for stale numbers each ship.
  </script>
</body></html>
```

Card contents (non-negotiable): image(s) with thumbnail strip + click-to-zoom lightbox, title,
shop (linked), price+currency, a few spec chips, a 1–2 sentence editorial **why-it-fits** note,
and a prominent **buy button** (`target="_blank" rel="noopener"`, canonical URL, no trackers).
Store `imgs` as the highest-res CDN URL and down-swap for display (`il_fullxfull`→`il_794xN`);
keep the full-res one for the lightbox.

**Theming:** give each bucket a mood that matches its content — dark/neon for moody, light for
soft/pastel, off-white/paper for vintage — via a per-section CSS scope (`#bucketA .card{…}`). The
products are the star; don't let chrome upstage them. Responsive grid
(`repeat(auto-fill,minmax(300px,1fr))`), no horizontal scroll, and on phones the row layout below.

## Phone layout: rows that open on tap

A full card is taller than a phone screen, so eighty of them in one column is a page nobody
finishes. Under 600px every card renders as a **row** (thumbnail, shop, title, price, "Details")
and opens into the full card on tap. Eighty rows come to about twenty screens; the same cards
full-size came to about a hundred. Desktop is untouched.

Markup: one button inside the card body, straight after the price.

```html
<button class="more" type="button" aria-expanded="false">Details ▾</button>
```

CSS, after the card rules. Class names are the card's own parts; rename to match the page.

```css
.card[hidden]{display:none!important}   /* see the first trap below */
.more{display:none}
@media (max-width:600px){
  section{padding:30px 0 26px}
  .intro{font-size:15px;margin-bottom:16px}
  .grid{grid-template-columns:1fr;gap:8px}
  .more{display:block;font:500 12px monospace;color:var(--muted);background:none;border:0;padding:0;text-align:left;cursor:pointer;touch-action:manipulation}
  .card.open .more{order:99;text-align:center;color:var(--ink);border:1.5px solid var(--hair);padding:9px 12px;margin-top:2px}
  .card:not(.open){display:grid;grid-template-columns:104px 1fr;cursor:pointer}
  .card:not(.open) .media{border-bottom:0;border-right:1.5px solid var(--ink);display:flex;align-items:center}
  .card:not(.open) .main{width:104px;height:104px;aspect-ratio:auto;cursor:pointer}
  .card:not(.open) .noimg{width:104px;height:100%;min-height:104px;aspect-ratio:auto;font-size:13px;padding:6px}
  .card:not(.open) .thumbs,.card:not(.open) .variant,.card:not(.open) .chips,.card:not(.open) .note,
  .card:not(.open) .rating,.card:not(.open) .actions{display:none}
  .card:not(.open) .body{padding:9px 12px;gap:3px;justify-content:center;min-width:0}
  .card:not(.open) h3{font-size:16px}
  .card:not(.open) .shop{font-size:10.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .card:not(.open) .rank{top:5px;left:5px;font-size:10.5px;padding:0 5px}
  .card:not(.open) .got{top:auto;bottom:6px;right:6px;font-size:11px}   /* every corner badge */
}
```

JS: one function, and two branches in the page's delegated click handler, placed **before** the
thumbnail and lightbox branches so a tap on a row's picture opens the row.

```js
const PHONE = matchMedia('(max-width:600px)');
function openCard(c, on){
  c.classList.toggle('open', on);
  const b = c.querySelector('.more'); b.setAttribute('aria-expanded', on); b.textContent = on ? 'Close ▴' : 'Details ▾';
  if (!on) c.scrollIntoView({block:'nearest'});   // closing a tall card shouldn't strand the reader
}
// inside document.addEventListener('click', e => { … })
const more = e.target.closest('.more');
if (more){ const c = more.closest('.card'); openCard(c, !c.classList.contains('open')); return; }
const shut = e.target.closest('.card:not(.open)');
if (shut && PHONE.matches && !e.target.closest('a,button')){ openCard(shut, true); return; }
```

Three traps:

- **Filters stop hiding cards** (this one reached a live page). `.card:not(.open){display:grid}` outranks `.card[hidden]{display:none}`,
  so filtered-out cards stay on screen while the chip counts go on changing. The `!important` on
  the hidden rule is the fix. A filter that hides cards another way (a class, a body class) needs
  the same check.
- **Corner badges collide.** Anything absolutely positioned on the card (rank, "bought", a pick
  star, a centred stamp) was placed for a 4:3 picture and lands on the title in a row. Give each a
  small corner position under `.card:not(.open)`, and where two badges would share a corner, show
  the one a shopper needs (bought beats picked).
- **Jump links land on a row.** A "top picks" link that scrolls to a card should also open it on a
  phone: `if (PHONE.matches) openCard(card, true)` before the scroll.

A filtered phone list reads shorter still if a section with no matching cards hides itself
(`section.hidden = n === 0`). Do that only on a page with no jump nav, so that no link points at
a hidden section.

Done when, at 375px wide: every filter chip leaves exactly its count of cards displayed
(count `getComputedStyle(card).display !== 'none'`, not the `hidden` attribute), a row opens and
closes, the page has no horizontal scroll, and a phone screenshot shows a row with each badge the
page uses. A browser that has the page cached will pass or fail on the old CSS: reload with a
fresh query string after a rebuild.

## Link back to the skill — optional, but appreciated

Every lookbook is built by this skill, and a reader who likes the page has no way to find the thing
that made it. The masthead **kicker** is the natural home for that: render the words *"A shopping
lookbook"* as a link to the skill repo, and leave the rest of the kicker as the page's own framing.

```html
<div class="kicker">
  <a href="https://github.com/DrewHoo/shopping-lookbook" target="_blank" rel="noopener">A shopping
  lookbook</a> · built around a big-head fit
</div>
```

Style it as provenance, not an ad — inherit the kicker's colour and size, and carry a **faint but
visible** underline that firms up on hover. Don't make it invisible-until-hover: nobody hovers a
kicker, so a fully transparent underline reads as clean while quietly defeating the entire point.
Discoverable and quiet, not hidden:

```css
.kicker a{color:inherit;text-decoration:none;transition:.15s;
          border-bottom:1px solid color-mix(in srgb,currentColor 35%,transparent)}
.kicker a:hover{border-bottom-color:currentColor}
```

**This is a courtesy, not a requirement.** The page belongs to the user, not to the skill. So:

- **Default it on**, and **say so in the ship note** — one line, so the user knows it's there and
  knows it's theirs to remove.
- **If they'd rather not carry it, drop it immediately** — no argument, no negotiation, no asking
  twice.
- **Never re-add it on a later pass.** A recuration round rebuilds the masthead; if the user removed
  the link in round one, it stays removed. Silently reinstating something the user deleted is worse
  than never having asked.
- **Never** make it a floating badge, a footer banner, or anything that competes with the products.
  One link, in the kicker, in the page's own type.

## Optional: a compatibility "lens" (turn the gallery into a tool)

When the collection is being shopped against a specific context the user cares about — a particular
device, room size, dietary rule, budget — add a data-driven **lens**. It's the highest-leverage
upgrade you can make and it keeps the honest "near-miss with a path" curation, just interactive.

Tag each item in the data with its verdict (e.g. `fit: "native" | "with-kit" | "no"`, plus a short
`fitNote`), then layer on:

- **A control panel** — an on/off toggle + filter chips ("All / Ready / Needs an add-on"), plus a
  one-line explainer and (nice touch) a tiny SVG diagram of the requirement. Wire the toggle/filters
  to **`<body>` classes** and drive everything from CSS — no re-render needed.
- **Per-card grading** — a corner ribbon + a one-line verdict, colour-coded by state. Compute a
  **derived value** in the card (e.g. `price + kit ≈ $X ready-to-use`) so the true cost is visible.
- **Sort compatible items to the top** of each section (stable sort by a `rank` map), and show live
  counts (`N ready · M need a kit`) computed from the data.
- **A "universal fix" shelf** — a small section listing the one accessory (or few) that unlocks the
  "with-kit" items, with match guidance ("light kit for pastel sets, black for dark ones").

Implementation is a few CSS rules keyed off `body.lens` / `body.lens-ready` + a `data-fit` attribute
per card, plus a render tweak and counts from the array. Default the lens **on** when you built the
page *for* this user's context; keep the toggle so a general visitor can switch it off. Local images
(host under `img/` and commit) are fine to mix with hot-linked CDN ones when a source (Amazon/eBay)
won't reliably hot-link.

## OG share image (sharp, generated locally)

Generate a 1200×630 `og.png` once with a local `sharp` script and **commit the PNG** — this keeps
CI a dependency-free static upload (no `sharp`/`lightningcss` Linux-binary headaches). Compose an
SVG (gradient title + a few representative swatches/thumbnails per bucket) and rasterize:

```js
import sharp from 'sharp';
const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="630">…</svg>`;
await sharp(Buffer.from(svg)).png().toFile(process.argv[2] || 'og.png');
```

Run it from a scratch dir (`pnpm add sharp`) writing into the repo; verify by opening the PNG.

## Deploy to GitHub Pages (static, Actions)

`.github/workflows/deploy.yml` — upload the repo root, no build:

```yaml
name: Deploy to GitHub Pages
on: { push: { branches: ['main'] }, workflow_dispatch: {} }
permissions: { contents: read, pages: write, id-token: write }
concurrency: { group: 'pages', cancel-in-progress: false }
jobs:
  deploy:
    environment: { name: github-pages, url: "${{ steps.deployment.outputs.page_url }}" }
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: '.' }
      - id: deployment
        uses: actions/deploy-pages@v4
```

### The ordering gotcha (will bite you once)

The **first push fires the workflow before Pages is enabled**, so `configure-pages` fails with
*"Get Pages site failed … Not Found."* Enable Pages right after the first push, then rerun:

```bash
gh api -X POST repos/<OWNER>/<REPO>/pages -f build_type=workflow   # PUT if it already exists
gh run rerun <failed-run-id>        # or just push again
```

Then verify for real:

```bash
curl -s -o /dev/null -w '%{http_code}' https://<owner-site>/<repo>/     # expect 200
curl -s https://<owner-site>/<repo>/ | grep -c '<a distinctive live string>'   # confirm latest content, not a stale cache
curl -s -o /dev/null -w '%{http_code}' https://<owner-site>/<repo>/og.png       # 200
```

For sibling sites under `drewhoover.com`: any public repo under the `DrewHoo` user auto-serves at
`drewhoover.com/<repo>/` — no per-project DNS. Repo name = URL path.

## List it on the owner's lookbook index

A lookbook is shipped when the owner's index of lookbooks links to it. Add the entry in the same
pass as the deploy, once the live page returns 200. An owner with no such index gets one line in
the ship note saying nothing indexes the page.

For `drewhoover.com` the index is the "shopping lookbooks" tab of the favorites page,
`https://drewhoover.com/favorites/#lookbooks`. It lives in the index-site repo
`DrewHoo/DrewHoo.github.io` (usually cloned at `~/Projects/DrewHoo.github.io`), in
`src/pages/favorites.astro` under `#panel-lookbooks`:

1. **Pull first.** The clone is often behind `origin/main`.
2. **Thumbnail.** Convert the lookbook's `og.png` to
   `public/images/favorites/lookbooks/<repo>.webp` at 1200×630. A lookbook with no `og.png` gets a
   1200×630 screenshot of the top of its page.
3. **Entry.** Copy the newest `.entry` block and put the new one first; the tab runs newest first.
   Fill in the link, a short plain title, the `<time>` with the ship date, and the thumbnail path.
4. **Note.** The paragraph under the thumbnail is the owner's first-person note on why they wanted
   the thing. Build it from their own words in the brief, keeping their phrasing and their reasons,
   and quote it in the ship note so they can rewrite it.
5. **Commit only those two files and push `main`.** The clone holds the owner's uncommitted
   drafts; stage the page and the thumbnail by path. The push deploys the site.
6. **Verify.** The live tab lists the lookbook first and its thumbnail loads.

The sitemap is built from this tab's links, so the entry is also what gets a lookbook crawled.

## The publishing guardrail (important)

You **cannot** create the public repo yourself: the auto-mode safety classifier blocks
`gh repo create --public` as a public-data-sharing upload, and it sits **above** the permission
allowlist — a `Bash(gh repo *)` allow-rule does *not* clear it, and you must not disable the
`autoMode` classifier to get around it. **Ask the user to create the empty public repo** (github.com/new,
no README) or run `gh repo create … --public` in their own interactive terminal. Once the repo
exists, `git remote add origin … && git push -u origin main` is fine, and you finish the rest
(enable Pages, rerun, verify).

## Local preview before shipping

Serve the folder (`python3 -m http.server`) and drive it with the preview MCP: confirm card count
and per-bucket counts, that every card image loads (`naturalWidth>0`, zero broken), and that
source-aware buy buttons point at the right URLs. Fix, then push.
