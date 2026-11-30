# Content Content — Claude Code context

This is the working site for Content Content, an independent content design practice run by Sam Brady. Based in Barcelona. Focused on startups, but takes work from businesses of any size, see Practice positioning.

---

## Repo structure

```
site/
  index.html            # Homepage
  404.html              # Site-wide not found
  services/index.html   # Services: The range, The approach, Where to start
  services/clarity-check/          # The entry offer, first step for new clients
  services/flow-rebuild/           # Fixed-scope journey rebuild, under review
  case-studies/index.html          # Case studies index
  case-studies/benefits/           # Case study
  case-studies/knowledge-hub/      # Case study
  case-studies/shelter/            # Case study
  case-studies/training-ai/        # Case study
  field-notes/index.html
  about/index.html
  contact/index.html
  privacy/index.html    # Privacy policy (live 26 October 2026)
  terms/index.html      # Terms of use, the website-level terms
  brand/                # Favicons, logo PNGs, and the og-image link preview card
  README.md
  CLAUDE.md
  drafts/               # Internal, gitignored, never published
```

Every page and case study is a folder with an `index.html`, linked with a trailing slash (`/case-studies/shelter/`). Check existing pages before creating new ones and copy the nearest one's shell rather than rebuilding it.

Pages are self-contained: each carries its own `<style>` block, mosaic script and nav-toggle script. There is no shared stylesheet and no build step, so a change to a shared component has to be repeated in every page that uses it.

---

## Copy docs

`drafts/` is an Obsidian vault holding one markdown copy doc per page (`Contact.md`, `Homepage.md`, `Services.md`, `Case studies/`). It is gitignored and never published.

**Any change to copy on a page must be made in that page's copy doc in the same pass.** The doc is the record of what the page says and why, so a page edited without it goes stale immediately and the reasoning behind a line is lost. This applies to headlines, ledes, body copy, button labels, form labels and microcopy. It does not apply to markup, styling or script changes that leave the words alone.

When copy is cut rather than changed, move it into a "Cut from the page" section in the doc with the reason, rather than deleting it. Cut copy gets reconsidered, and the reason it went is the useful part.

If a page has no copy doc yet, create one, following the structure of the nearest existing doc.

---

## Brand

**All visual tokens live in `DESIGN.md` at the repo parent, and that file is the only source of truth for them.** Do not duplicate colours, type scales, spacing or component markup into this file. If something here ever contradicts `DESIGN.md` on a visual question, `DESIGN.md` wins. On a copy or voice question, this file wins.

The short version, enough to spot when something is off brand:

- Anchors are Oxford Navy `#003262`, Air Force Blue `#46809B`, White Smoke `#F6F5F3`. Body text is Ink `#12222B`, links and CTAs are Coral `#B23A2E`.
- Type is Fugaz One (display only, one hero line per page), Work Sans (headings and body), Spectral (personal and long-form), IBM Plex Mono (labels, eyebrows, prices).
- Air Force Blue is never used for text under 24px, on any background. It fails AA. Use Muted slate `#46545C` for small labels.
- Max container 1080px, 24px gutters, single breakpoint at 768px.
- Borders over shadows, always.
- The mosaic strip appears exactly twice per page: the top edge of the first white section, and the top edge of the footer. Field notes and Case studies are the exception, the strip runs on the first Content card's top edge instead, see `DESIGN.md` §5.

Section backgrounds follow a fixed rhythm, documented in `DESIGN.md` §8. The hero is always White Smoke and the section after it is always white with the mosaic strip, except Content-card grid pages (Field notes, Case studies) which stay White Smoke straight through.

---

## Writing rules

These are non-negotiable and apply to all copy on the site:

- **Never use em dashes.** Anywhere. No exceptions.
- **UK English** throughout (colour, behaviour, organised, etc.)
- **"We" is allowed for the practice.** Changed 12 October 2026 on Sam's call: "I" and "me" in offer copy make Content Content read as a freelancer, which the positioning rules out. The limit is that "we" must never imply a team. No "our team", "our designers", "one of us" or anything that suggests headcount. "We" speaks for the practice the way a studio's name does. Where a sentence works with "Content Content" as the subject, or with no pronoun at all, that is often cleaner than either.
- **"Content Content" is the subject for structural claims** — what the practice offers, how it's built, its positioning, its scope. "Content Content has been built as a practice so...", not a claim that needs Sam's name attached. This is a deliberate choice (decided 7 August 2026, About page): "practice" is a category term like "studio", it describes how a business is organised, not something that has to be earned through track record before it's used.
- **"I" is narrow.** Keep it only where the copy is unmistakably Sam personally: Field notes and the About page's "human in the loop" section. Offer copy, CTAs, form copy and microcopy use "we", "Content Content" or no pronoun. Live pages still carry "I" and "me" from before this change and have not been swept.
- **Never refer to Sam in the third person.** "Run by Sam", "Sam does the work" and similar constructions are off-brand, even inside otherwise entity-led copy. It's "Content Content" (the entity), "we", or "I" where the copy is personal, never "Sam" as a named third party in running copy.
- **Collaborative "we" is allowed**, meaning Sam and the client together: "we'll work together to define the scope", "once we know what needs to change". This and the practice "we" can sit side by side. The only test for either is that it never implies a team.
- **No "users"** except in genuinely technical contexts. Say "employees", "people", "founders".
- **No three-part list rhythms** — "not just X, but Y and Z" is the clearest AI tell.
- **No staccato drama** — avoid several short fragments in a row for effect.
- **No importance-puffing openers** — nothing that inflates the significance before making the point.
- **No AI-sounding constructions** — run a Slop Mop pass on all copy before publishing.
- **No colons used as rhythmic pauses** — a colon should introduce content, not create drama.
- **Never justify "practice" by comparing it to another category** ("the same way a design studio is a studio", "like a law practice"). State the practice's own position directly. An analogy to borrow legitimacy from reads as less confident, not more.

---

## Page titles

The homepage is the only one that names the practice:

**Content Content. A UX content practice**

**Every other page is its own name and nothing else.** "Field notes", "About", "Flow Rebuild", "Turning an AI chatbot into a trusted support channel". No brand suffix and no separator.

They used to read "Field notes · Content Content". The interpunct went on 25 August 2026 for reading as an AI tell, and swapping the character was not the fix: a full stop works on a long title and clips badly on "About." and "Contact.", which is half the site. Dropping the suffix removed the need for a separator at all. A browser tab truncates before it reaches the suffix anyway, so the brand was invisible exactly where it was supposed to be doing work.

**Barcelona appears in no title.** It is in the meta descriptions, where the following clause answers it: "Barcelona based, working with teams everywhere." (The footer line says "businesses"; the homepage description says "teams" because "businesses" is already in its first sentence.) A place reassures someone who is already interested and filters someone who is not, so it belongs after the interest, not before it.

**A title lives in three places.** `<title>`, `og:title` and `twitter:title` all carry the same string so there is one thing to edit. Change all three together, then re-run the LinkedIn Post Inspector or the old one stays cached.

---

## Header punctuation

Three heading tiers, each with a fixed terminal-punctuation rule. Internal punctuation (commas, ampersands, colons) is always fine in any tier, this only governs the last character.

- **Hero headline** (Fugaz One, the page H1) — no terminal punctuation. Exception: the homepage headline, "Content, Designed."
- **Subheading** (Work Sans 600, Oxford Navy) — no terminal punctuation. Applies the same way whether it's acting as a hero line under the H1 or as a section label (e.g. "The symptoms", "The response"). Question marks are exempt where the heading is a genuine question, e.g. FAQ accordion summaries, the "?" is doing grammatical work, not decorating a fullstop.
- **Lead paragraph** (Work Sans 400, Ink) — ends in a full stop. Only appears when there's real sentence-like copy to add after the title and subheading, not every page needs one. **This applies to every lead on the page, not only the hero's.** The lead sitting under a section `h2` is the same tier and takes the same full stop. Four of them were published without one across `/services/` and `/services/flow-rebuild/` before this was caught on 21 August 2026. If a lead cannot take a full stop without reading as a broken sentence, the copy is a fragment leaning on the list below it, so rewrite the lead rather than dropping the full stop.


---

## List punctuation

Bullets and numbered lists were punctuated by whoever wrote them until 26 August 2026, when `/services/flow-rebuild/` had two identical-looking tick lists two sections apart, one ending in full stops and one not.

**Punctuate a list as a unit, never item by item.**

- **A list of labels or terms takes no full stops.** Short items, no finite verb, naming a thing rather than saying something about it. The product content lists on the content ownership field note ("Push and in-app notifications", "Alt text on images", "Blogs"), and the range list on `/services/`.
- **Every other list takes a full stop on every item.** Once the items are copy, a clause or a sentence, they all get one, including the items in that list that are fragments.

The second half is the part that keeps a list from going ragged. A list that mixes a sentence with three fragments still takes full stops throughout, because the alternative is punctuation that changes halfway down and reads as an oversight. "How it works" on `/services/flow-rebuild/` is the example: four of its five steps are fragments, and all five end in a full stop.

**Never publish a list where some items end in a full stop and others do not.** If one item forces stops onto a list where they look wrong, the copy is the problem, so rewrite the item rather than splitting the punctuation.

A tooltip or gloss attached to a list item is not a bullet and is not covered by this. The `/services/` range list keeps its unpunctuated tooltips.

---

## Case study conventions

- Structure: Situation, Task, Action (with h3 sub-sections), Result
- Metrics panel at the top: 2 or 3 stats max, Fugaz One number + IBM Plex Mono label
- Callout blocks for key insights: use the callout family in `DESIGN.md` §6, pick the one whose job matches. Do not invent a fifth treatment.
- Before/after images go in the case study folder, named: `before-[descriptor].png` / `after-[descriptor].png`
- Footnotes for data caveats: IBM Plex Mono, small, honest
- Only use metrics that would hold up under interview scrutiny. Drop weak figures rather than spin them.
- **No approximation tildes on stats.** Write "55%", never "~55%". A figure either holds up stated plainly or it should not be published, and the tilde just advertises the doubt. Removed site-wide on 5 August 2026.
- Attribute in-house work accurately. Collaborative decisions are "working with the designer, I..." not solo claims.

---

## Practice positioning

**Locked 12 October 2026, Sam's call.**

| | |
|---|---|
| **Label** | **An independent UX content practice.** Use it wherever the practice is named after "Content Content": the homepage title, the practice statement, meta descriptions, LinkedIn, introductions. |
| **Accepted variations** | "a UX focused content practice", and the original "a content design practice". Use a variation where the main label reads awkwardly in the sentence, never to swap categories. |
| **Brand line** | Content, Designed. |
| **What the words mean** | "Practice" is a focus on the craft. The craft is content. The approach is content design, the method behind all of the work. Sam may refine the wording of this; the About page is where it gets explained. |
| **What it does** | Helping businesses get the words and structure in their product right, so people can finish what they came to do. (Homepage hero.) |
| **Who for** | Any business with a digital product or service. Startups are a focus, not a filter. |
| **What you hire it for** | UX content, Content strategy, AI experiences. (`/services/` groups.) |
| **What it isn't** | Marketing copy, SEO, content production at volume. |
| **Differentiator** | Not yet locked. Candidate: the same practice that finds the problem fixes it, in your own tools. |

Why "UX content": people know "UX" far better than "content design" or "product content", and it matches the first service group. "Content design" moves from the label to the method, so it is still named, just not as the thing being sold. "Practice" stays, decided 7 August 2026 and reconfirmed here.

- **Not** a freelancer or contractor. An independent practice.
- **Focus is startups, but the practice takes work from businesses of any size.** Most clients will be teams with no content design function. Teams that already have content designers are not the target; if they hire Content Content it is as extra capacity, through day-rate work.
- **Startups are never named in a hero.** Decided 5 October 2026, after LinkedIn feedback that the site did not say what was on offer or who it was for. Naming startups up top filters out the charity, scale-up and SME work the practice also takes, and the case studies (Shelter is a charity) would read as off-brief. Hero copy speaks to "businesses" or "your audience". On 12 October 2026 Sam broadened the rest of the site to match: the footer line, the meta descriptions and the homepage bio now say "businesses" where they said "startups", and the services FAQ "Do you only work with startups?" became "Who do you work with?", which names startups as one kind of client among several. The startup focus now lives only in that FAQ, the founder-voiced symptoms and the About page, which is still to be reviewed with the positioning work.
- **Say what the work is in concrete terms before anything abstract.** Every hero should answer which content, and what it is for, in plain words. The services hero does it in one line: "Content Content makes sure every word (and piece of info) your audience reads is clear and useful for what they're trying to do." Name real places (onboarding, checkout, emails, help centres) rather than "content", "information" or "journey" on their own, which a marketing reader takes to mean blogs and SEO.
- **"Content design" can appear above the fold, but never unexplained.** This replaces the earlier rule that it should not appear above the fold at all, which the homepage hero ("An independent content design practice") already broke. Where the term is defined, pair it with "UX writing", the name buyers recognise: "Content design, often known as UX writing, is the design discipline for a product's words and structure." That matches the field note "What is content design?", which treats the titles as roughly interchangeable.
- **Positioned as content consultancy run through a content design approach**, not a UX writing service that fills in screens. Lists of places the work shows up (the homepage "Where you'll find it" list) are examples, never the boundary of the offer.
- Symptoms founders recognise (conversion drop-off, onboarding confusion) still lead the homepage after the hero.
- Site should read as an active practice, not an archived portfolio.

### The offer

Sold as a sequence rather than a menu. Published prices are always "from", never a range.

| | Price | On the site |
|---|---|---|
| **Clarity Check** | From €2,500, credited against follow-on work (was €300 fixed until 30 November 2026) | `/services/` "Where to start", the only item since 27 October 2026. Own page at `/services/clarity-check/`, live 27 October 2026, rescoped 30 November 2026 as a whole-product UX review for funded startups |
| **Flow Rebuild** | From €4,500 | Taken out of "Where to start" on 27 October 2026. Its page `/services/flow-rebuild/` stays live, but nothing on the site links to it any more (the last link, in a field note, moved to the Clarity Check on 27 October 2026). Retire it with a 301 to `/services/clarity-check/` if Sam decides to. About, Contact and the case studies point to the Clarity Check since 27 October 2026. Under review: Sam expects to retire it if no Clarity Check ends in a Rebuild-shaped stage |
| **Embedded content design** | Day rate | Never published. Quoted when asked. |
| **Content System** | From €7,500, four weeks | Own page, not yet built |

**Flow Review was withdrawn on 21 August 2026** and its page pulled down, `_redirects` 301s the URL to `/services/`. Do not reintroduce it. The **Clarity Check** (named 26 October 2026) is a separate offer, not the Review coming back. Since 30 November 2026 it's a whole-product UX review led by the words, sold call-first, priced "from" (Sam sends a fixed price after the call, never on it), ending in a report and a priced backlog, with its fee credited against the next step. The Clarity Check page alone uses "Content Content" instead of "we" (Sam's call, this page only). The diagnostic work did not disappear, it folded into the Flow Rebuild, which now opens by auditing the journey. One reference survives on `/services/flow-rebuild/`, a precondition in "What I need from you" saying a completed Review is required, and it still needs rewriting.

Rules that shape the copy:

- **Never call these "packages".** They are a sequence, not a tiered menu, and "packages" reads as marketplace pricing. The services page calls the section "Where to start".
- **Never publish the day rate**, and never state a day count for a fixed-price piece of work. Sell the deadline and the outcome, not the input. A published day rate caps every fixed price, because the client just divides.
- **Never state a count of anything.** No screens, fixes, words or pages. Scope by boundary, which is what stops the work being priced by units.
- Never build a three-column pricing layout. There is no middle option because there is no choice.
- The Content System is not referenced anywhere until its page exists.

---

## Legal pages

`/privacy/` and `/terms/` went live on 26 October 2026, linked from every footer after About, and from a line above the contact form's Send button. Both are built on the field-note shell with calmer Work Sans headings (`.legal`). Their drafts and reasoning are in `drafts/Legal/`.

- They name Sam as the person responsible. That's a legal requirement, and the one allowed exception to the "never refer to Sam in the third person" rule.
- They say nothing about autónomo status, NIF or address yet. Once Sam is registered, add the legal notice details (NIF, address) to `/terms/`, as Spanish law (LSSI) requires, and update both pages' dates.
- Change these pages' wording only with the matching draft in `drafts/Legal/`. Every new tool that handles personal data needs a row in the privacy policy's provider table.
- Offer-specific terms (the Clarity Check) live with the offer, not here.

## Nav

In order, on every page:

- Services (`/services/`)
- Field notes (`/field-notes/`)
- Case studies (`/case-studies/`)
- About (`/about/`)
- Contact (`/contact/`), styled as a coral outline button, not a plain link

The current page's link carries `aria-current="page"`. The 404 sets it on nothing.

---

## Deployment

- Auto-deploys from GitHub repo: `Brady-Sam/Content-Content`. Push to main triggers deploy. No build step.
- `_redirects` at the repo root 301s `/work/*` to `/case-studies/*`, and `/services/flow-review/` and `/book/` to `/services/` and `/contact/`. All of these paths had been live and shared before they moved or were withdrawn. Do not delete this file, and add to it rather than replacing it if another path moves.
- **`DESIGN.md` and `drafts/` are mirrored to a private repo on every push.** Neither can live in this repo, because there is no build step so anything committed here is served publicly. Both are backed up instead by `../design-docs-mirror/`, driven by a `pre-push` hook in `site/.git/hooks/`. Edit the originals, never the mirror. Git does not version hooks, so **after a fresh clone the hook has to be put back**, and a copy is kept at `../design-docs-mirror/pre-push` for that. The hook swallows every error and exits 0, so a backup failure can never block a deploy, but it does print its result, so watch for "push FAILED" or "no remote yet" in the push output.
- **The footer "Content counter" is derived, not written.** A `pre-commit` hook in `site/.git/hooks/` recounts the word "content" in the visible body copy of every published page (brand name included, so "Content Content" is two; `case-studies/knowledge-hub` excluded) and writes `content-count.json`, staging it into the commit. Each footer carries a baked-in fallback number and a script that swaps in the JSON value on load. The counter's own markup and script are wrapped in `<!-- content-counter -->` comments and stripped before counting, so it never counts itself. **Never hand-edit the number or `content-count.json`.** Same as `pre-push`: the hook swallows every error and exits 0, git does not version it, so after a fresh clone put it back from the copy kept at `../design-docs-mirror/pre-commit`. The count logic (an inline Python block) lives entirely in the hook, there is no separate script. The counter copy is documented in `drafts/Homepage.md` with the rest of the footer.
- **HTML is cached at the Cloudflare edge and is not purged on deploy.** For several minutes after every push, requests return either the old or the new page depending on which edge node answers. Verify a deploy across a wide sample of requests, not one or two, or it will look live when it is not. A Cache Rule bypassing cache for `text/html` would fix this properly and has not been set up.
- The contact form posts to `/api/contact`, handled by a separate Worker that lives outside this repo (`../contact-worker`) so its source is never served publicly. The same Worker handles `/api/booking`, which receives the Cal.com webhook and emails a briefing on whoever booked. Dormant since 13 October 2026: bookings now go through Calendly, whose free plan has no webhooks, so no briefing email is sent.
- `/contact/` embeds the **Calendly** Discovery call (`calendly.com/sam-contentcontent/discovery-call`, 15 minutes since 26 October 2026, was 45, Google Meet), since 13 October 2026. Switched from Cal.com because Lisa.email books meetings through Calendly. The link is set once at the bottom of `contact/index.html`, and the first-touch UTM tags are passed into it so a booking records its channel. Free-plan limits: Calendly's colours and "Powered by Calendly" badge, no brand colours, no webhooks. To move back to Cal.com, revert the commit that made the switch; the Cal.com account and event still exist.
- **Known limitation (written for Cal.com, recheck for Calendly):** the Google Calendar invite showed the personal Gmail address in its organiser field. Sam has since connected the Con Con Google account, so this may no longer apply.
- `/book/` was retired on 12 October 2026 and 301s to `/contact/` (see `_redirects`). Every booking route already went to the embed on `/contact/`. Do not rebuild it as a separate page.
- **Cloudflare Web Analytics is live**, enabled in the dashboard on the Pages project. **The beacon is injected at the edge, not committed to this repo**, and Cloudflare only injects it for requests that look like a real browser. A plain `curl` sends no browser `User-Agent` and no `Accept: text/html`, gets no beacon, and looks exactly like a site with no analytics. Check with browser headers, or in a browser, before concluding it is missing. Token `a61f4cf5…`, verified 25 August 2026.
- **It has no conversion goals.** It reports page views, paths, referrers, country, browser, device and Core Web Vitals. It cannot tell you which page produced a booking. Lead-level attribution would have to come from the contact Worker, which currently records no referrer, landing page or UTM data.
- **Read Visits, not Page views.** Cloudflare counts a visit only when the referrer is a different host, so same-site navigation and your own clicking inflate page views and leave visits untouched.
- **Referrers will under-report social.** LinkedIn, Instagram and WhatsApp in-app browsers strip the referrer, so that traffic lands in "Direct". UTM-tag any link posted to them or the channels cannot be separated.
- **Hosting is a static-assets Worker named `content-content`**, not Pages, confirmed 12 October 2026. Its config is `wrangler.jsonc` in this repo. Two things it fixed. Missing routes returned an empty-bodied 404 because the Worker had no config and ran on the default `not_found_handling: "none"`; it is now `"404-page"`, which serves `404.html`. And the whole repo folder was being published, `.git` included; `.assetsignore` now keeps `.git`, `.claude`, `wrangler.jsonc`, `CLAUDE.md` and `README.md` off the site. Never rename the Worker in `wrangler.jsonc`: a different name deploys a second Worker instead of updating this one. Anything added to the repo is public unless it is listed in `.assetsignore`.

---

## Things to never do

- Never modify image files that are part of live case studies without Sam confirming
- Never introduce a third accent colour without discussion
- Never use `we` in a way that implies a team
- Never use em dashes
- Never phrase a header as a question
- Never call the offer "packages"
- Never publish the day rate, a day count, or a count of screens, fixes or pages
- Never duplicate visual tokens from `DESIGN.md` into this file
- Never change copy on a page without updating that page's copy doc in `drafts/` in the same pass
- Never publish a list with full stops on some items and not others, see List punctuation
