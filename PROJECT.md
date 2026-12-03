# Orryx Commodities L.L.C-FZ — Website, Version 2

A second, completely different design for the same client. Version 1 stays as it is in `~/orryx-commodities` (repo `ORRYX`). Nothing in Version 1 was changed.

- **Local folder:** `~/orryx-v2`
- **Local preview:** `cd ~/orryx-v2 && python3 -m http.server 5300` → http://localhost:5300/
- **Live site:** https://orryxcommodities.com on **Netlify** (site `orryxcommodities`, team alliancestreetgoa, linked to this repo: every push to `main` deploys; no build command, publishes the repo root). Backup address https://orryxcommodities.netlify.app. Moved from GitHub Pages on 3 Dec 2026 at the owner's request (GitHub's certificate was stuck).
- **Domain DNS:** registered at AE Server (my.aeserver.com). Nameservers changed 3 Dec 2026 to Netlify DNS: dns1–dns4.p04.nsone.net. Records are edited in Netlify (Domains → orryxcommodities.com), not in cPanel any more. Email still lives on the AE Server email plan: MX `mail.orryxcommodities.com`, and mail/webmail/ftp/cpanel/whm/webdisk/cpcalendars/cpcontacts → 84.16.234.35, plus SPF, DMARC and DKIM (`default._domainkey`) TXT, all copied exactly into Netlify DNS. If AE Server ever changes the email server or DKIM key, update it in Netlify. To undo: set the nameservers back to ns170/ns171.aeserver.com (that zone still exists in cPanel; its A records point to GitHub Pages). Before 3 Dec the domain showed an older WordPress site at 82.25.125.160.
- GitHub Pages is still switched on with the custom domain, so https://alliancestreetgoa-lang.github.io/OrryxV2/ forwards visitors to orryxcommodities.com.
- **Repo:** https://github.com/alliancestreetgoa-lang/OrryxV2 (public since 20 November 2026, because GitHub Pages needs a public repo on this plan; **push to `main` = deploy**, the live site updates in about a minute)
- **Built:** 20 November 2026

## The one rule that matters most: the logo

The owner said: use the registered logo **exactly as it is, with no changes**.

- The registered logo is the supplied file `assets/src/OC Logo - Dark Theme.png`.
- The site does not redraw it. `tools/trace_logo.py` follows the edges of that file point by point and writes the vector shapes. Check: `tools/compare.html` lays the vector over the original and counts differing pixels (1 of 1,573,538 differs by more than half; 237 by more than a quarter, all on soft edges).
- Never edit the logo shapes by hand, never type the name in a font to stand in for it, never use an AI redraw. A ChatGPT redraw was made early on 20 Nov and was thrown away because it was not exact.
- The orange mark never changes colour. Only the letters switch between white (on black) and black (on white), which are the two versions the owner supplied.
- **Top menu bar:** the logo sits straight on the bar with no box behind it (owner asked, 20 Nov: "remove logo background... only this logo on the top title bar"). An orange logo cannot sit on an orange bar, so in the orange template the bar itself is black.
- **Licence cards and footer:** the logo keeps its own black or white plate, in all three templates. Do not remove these unless the owner asks.
- To re-trace (only if the owner supplies a new logo file): replace the source file, run `python3 tools/trace_logo.py` from the project folder, then paste `tools/logo-defs.html` between the `LOGO-DEFS:START` and `LOGO-DEFS:END` marks in `index.html`.

Ready-made logo files for other uses are in `assets/logo/`: four SVG files (sharp at any size) and four PNG files 7,096 px wide (dark, light, transparent with white letters, transparent with black letters).

## Colours and type

Only the three logo colours are used, plus see-through versions of them:

| Colour | Value | Where it comes from |
|---|---|---|
| Orange | `#FE9102` | measured from the registered logo file |
| Black | `#000000` / `#060605` | logo background / letters in the supplied light version |
| White | `#FFFFFF` | logo letters |

Three colour templates, switched with the three dots in the menu bar (the choice is remembered on that device):

1. **Night** — black page, orange accents (the default).
2. **Day** — white page, orange accents, black text.
3. **Ember** — orange page, black accents.

**The background stays as it is.** Behind the page: soft colour that drifts slowly, a faint dashed outline of the logo mark, and a very fine grain. On 20 November 2026 this was replaced for an hour with a wall of glass tiles and re-styled panels; the owner had it undone the same day ("Undo the change. Bring back the background."). Do not replace or remove the background unless he asks for it in plain words.

Type: **Montserrat** for headings and labels (the closest web font to the logo's lettering) and **Manrope** for paragraphs. Arabic: Noto Kufi Arabic.

## The client (unchanged from Version 1)

| Item | Detail |
|---|---|
| Company | Orryx Commodities L.L.C-FZ (اوريكس كوموديتيز ش.ذ.م.م - منطقة حرة) |
| Free zone | Meydan Free Zone, Dubai, U.A.E. |
| Licence No. | 2538901.01 (formation No. 2538901) |
| Company type | Limited Liability Company |
| Manager | Stallone Dominic Shaikh |
| Issued / valid to | 17/10/2025 → 16/10/2027 |
| Address shown on the site | 104 Oxford Tower, Business Bay, Dubai, U.A.E. (owner, 30 Nov 2026; replaced the licence address Meydan Grandstand, 6th floor, Meydan Road, Nad Al Sheba everywhere, and the label "Registered address" became "Address") |

Licensed activities: 7020.00 management consultancy, 7020.11 strategy advisory, 6619.14 financial consultancy (activity authorisation issued 18/11/2026), 7490.02 business brokerage of small and medium sized businesses including professional practices, **not real estate brokerage**.

**Content rules (same as Version 1)**

- Do not claim commodity trading. It is not on the licence.
- Brokerage wording must keep "not real estate brokerage".
- Only state facts the client has given. No invented phone, email, clients or reviews.
- Our own wording, for the client to confirm: the four "feelings" and their quotes, the activity descriptions, the five-step method, the brokerage steps.

## Files

```
index.html          the home page (the traced logo shapes are near the top)
management-consultancy/ strategy-advisory/ financial-consultancy/ business-brokerage/
                    one index.html each: the four service pages, written by tools/build_pages.py
css/style.css       all styles; the three templates are the first three blocks, the service pages are near the end
js/main.js          motion and behaviour of the home page
js/page.js          motion and behaviour of the four service pages
vendor/             GSAP 3.12.5, ScrollTrigger, Lenis 1.1.14 (same local copies as Version 1)
assets/img/         hero, management, strategy, finance, brokerage, method, dubai, enquire (.webp),
                    favicon.png, apple-touch-icon.png, og.png
assets/src/         the three logo files the owner supplied + full-size originals of the eight pictures
assets/logo/        exact logo exports (SVG and 7,096 px PNG); mark-outline.svg is the faint pattern behind the service pages
tools/              trace_logo.py, logo-defs.html, compare.html (logo); build_pages.py (service pages)
```

No build step. Plain HTML, CSS and JavaScript.

## Sections (top to bottom)

1. **Opening** — the exact logo draws itself in, then the page lifts away. Shown once per visit: coming back from a service page, or arriving on a link to a section, skips it.
2. **Hero** — glass picture of the four services on an orange ribbon; headline "One continuous line from your question to a closed deal."; two buttons. (The four-facts glass bar — 4 activities / 2025 / L.L.C-FZ / days left — was removed at the owner's request on 30 Nov 2026.) The hero is always a dark scene, in every template.
3. **Moving band** — the four activity names; speeds up with scrolling.
4. **01 Start here** — "How does the business feel right now?" Four feelings (Stretched, Unsure, Exposed, Ready). Each one changes the quote, the answer and how the orb moves, and points to one licensed activity.
5. **02 Licensed activities** — four glass cards that stack on top of each other while scrolling, each with its picture, a small moving diagram and a link to its service page.
6. **03 Method** — built the same way as Version 1 because the owner asked for Version 1's scrolling motion here (20 Nov): a wavy line draws down the middle as you scroll, the five numbers light up as it reaches them, and the step cards arrive from the left and right in turn. Do not swap this motion for another.
7. **04 Brokerage desk** — seller ↔ Orryx logo ↔ buyer with flowing lines; Prepare, Match, Arrange.
8. **05 Licence** — heading, Arabic company name and the address box with Maps link. The glass licence card (days-remaining ring, licence rows, approval note) was removed from the home page at the owner's request on 30 Nov 2026 (commit after 4597118); the card's script is still in `js/main.js` and does nothing when the card is absent. Service-page licence cards are unchanged.
9. **06 Questions** — the same six questions and answers as Version 1.
10. **07 Enquire** — enquiry form.
11. **Footer** — details, template switch, the exact logo large.

## Service pages (added 20 November 2026)

Four separate pages, one per licensed activity, in the same design and the same three templates:

| Page | Folder |
|---|---|
| Management consultancy (7020.00) | `management-consultancy/` |
| Strategy advisory (7020.11) | `strategy-advisory/` |
| Financial consultancy (6619.14) | `financial-consultancy/` |
| Business brokerage (7490.02) | `business-brokerage/` |

Each page, top to bottom: hero with the service picture and "the question it answers"; 01 What it covers (four cards); 02 When it fits (four signs, each tick draws itself); 03 How it works (the same line-drawing motion as the home Method; five steps, or Prepare / Match / Arrange on the brokerage page); 04 Credentials (licence card for that activity, English and Arabic); 05 three questions; 06 the other three activities; a closing enquiry panel.

- The wording is the Version 1 service-page wording (one line of the strategy introduction was adjusted because the picture is different). Like Version 1, the "what it covers" and "signs" text is ours, for the client to confirm.
- **To change a page:** edit the text in `tools/build_pages.py` and run `python3 tools/build_pages.py` from the project folder. It rewrites all four pages. Hand edits to the four `index.html` files are lost on the next run.
- The home page links to them from: the four activity cards (title and "See what it covers"), the "See this service" link under the chosen feeling, and the footer.
- "Talk to us about this" on a service page opens the home enquiry form with that subject already chosen (`?about=management`, `strategy`, `finance` or `brokerage`).
- The logo on these pages is the exact SVG file from `assets/logo/` (white letters on dark, black letters on white).
- Like the home page they carry `noindex` and no search data (JSON-LD) yet. Add both only if Version 2 becomes the real site.

## Pictures

Eight pictures were generated on 20 November 2026 in ChatGPT (Chrome), in one chat titled "Recreate exact logo image". Shared style: clear liquid glass, glowing orange light, pure black background, no text. They are always shown inside dark frames, so they look right in all three templates.

## How to change things

- **Enquiry email:** set `CONTACT_EMAIL` at the top of `js/main.js`. While it is empty the form shows a holding message.
- **After editing CSS or JS:** raise the `?v=` number on the `style.css` and `main.js` links in `index.html`, or browsers keep showing the old version.
- **Licence renewal:** the dates are in `js/main.js` (`start` and `end`) and as text in `index.html` (licence card, Questions, footer).
- **Testing the opening:** add `?hold=1.2` to the address to freeze the opening animation at that second.

## Things learned while building (for whoever edits next)

- GSAP rounds pixel values to whole numbers unless `autoRound: false` is set. This froze the line-drawing and the licence ring until fixed.
- Do not put a CSS `transition: transform` on anything GSAP also moves. Hover moves here use the separate `translate` property instead.
- `img { max-width: 100% }` silently caps a picture that is meant to be wider than the screen (phone hero). That rule has `max-width: none`.
- When GSAP animates a CSS `filter`, state the start value too (`fromTo`). Without it the stacked activity cards faded through black.
- The Method line is drawn by the script to the real height of the list (`layoutFlow`), so its length is always right; it is redrawn when the window changes size.
- Full-page screenshots give wrong results because the hero uses screen-height units. Take screen-sized shots while scrolling.

## Tested

20 November 2026, all with no errors and no sideways scrolling: 1440×850 (all three templates, every section), 1366×768, 1280×620 (hero fits one screen), 1024×768, 768×1024, 390×720, 360×640. Service pages: every section at 1440×850 (one page in each template) and 390×720, plus the round trip home → service page → enquiry form.

## Open items

- Live on GitHub Pages from 20 November 2026; on Netlify from 3 December 2026. Every push to `main` goes live, so test locally first.
- The pages still carry `noindex`, so search engines ignore this version while two versions are live. Remove that line (and add the Version 1 search files: JSON-LD, sitemap.xml, robots.txt, llms.txt) only if this version is chosen as the real site.
- Email **info@orryxcommodities.com** and phone **+971 55 560 1589** added 30 Nov 2026 (owner): enquiry section, home question "Where is Orryx based", footer on every page; `CONTACT_EMAIL` in `js/main.js` is set, so "Send enquiry" opens the visitor's mail app addressed to that email (no server; nothing is stored). Domain orryxcommodities.com connected 3 Dec 2026 (owner).
- Client to confirm our descriptive wording, as in Version 1.

## Changes 30 November 2026 (owner)

- Address everywhere is now 104 Oxford Tower, Business Bay, Dubai, U.A.E. (label "Address", not "Registered address").
- Home: licence card removed; hero facts bar removed.
- The orange activity-code pills (7020.00, 7020.11, 6619.14, 7490.02) removed everywhere: home feelings panel and activity cards, service-page top line and "other activities" cards. The codes still appear in the service-page licence cards and inside some question answers and page descriptions.

## M&A becomes the main work (30 November 2026, owner)

The owner said mergers and acquisitions (buying and selling companies) is now the primary function of the business, with the other licensed activities alongside. Changes:

- Hero: "Selling a company. Buying one. Through to a closed deal." Second button "How a deal works" goes to the M&A section.
- The old 04 Brokerage desk section is now **01 Mergers & acquisitions** and sits straight after the moving band (id stays `brokerage`, so old links still work). Four steps A–D: Prepare, Match, Negotiate, Close.
- **Current mandate card: REMOVED on 30 Nov at the owner's request** (also its mentions in the questions on the home and M&A pages). The site names no specific deal. Deal documents are confidential: never put deal names, figures or files in this repo (it is public).
- Sections renumbered: 01 M&A, 02 Start here, 03 Licensed activities (M&A card first), 04 Method, 05 Licence, 06 Questions, 07 Enquire. Menu: M&A first, "Brokerage" link removed.
- Questions: two added (who Orryx acts for; deals outside the UAE). Enquiry form: "Sell or buy" first and chosen by default (value "Mergers and acquisitions").
- Service page `business-brokerage/` is now titled "Mergers & acquisitions" (folder name unchanged); four steps; extra question. Licence card there still says "Business brokerage activities" because that is the licence wording.
- Lesson: `js/main.js` used `$('.flow')` for the Method line; the M&A section's SVG paths also have class `flow`, so once M&A moved above Method the line broke. It is now `$('div.flow')`.
- Licence scope check: the deal company has about 60 staff, so it is a small or medium sized business, inside the 7490.02 wording.

