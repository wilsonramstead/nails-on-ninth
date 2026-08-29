# Nails on Ninth — demo site

Demo site built by Wilson Innovations for **Nails On Ninth - Natural Healthy Nails**,
3214 9th St N, St. Petersburg, FL 33704 · (727) 289-9300.

- **Wave:** 95 (PINBEAUTY wave 2 — St. Pete, 9th St)
- **Built:** 2026-08-31
- **Live:** https://wilsoninnovations.net/nails-on-ninth/
- **Tier:** 1 — Clean Slate (the quiet / natural-healthy pole; restraint is the design move)
- **Fonts:** Grape Nuts (wordmark + two hand-written accents only) + Nunito (all display and body duty)
- **Palette:** warm cream ground (#FBF7F1 / #F5EFE5), deep sage (#4E5C49 / #7D8F76), blush (#E3C6BB),
  low-light lamp amber (#D8A45C) — derived from the studio's own interior photos
- **Status flags:** `noindex` + demo comment in place · footer credit present · no contact forms ·
  no fixed bottom call bar · reviews grid 2-column on desktop, 1-column mobile

## Provenance — facts on the page

Everything on the page comes from the business's Google Business Profile (place
`ChIJN2OMSMrhwogR8IDk0B3HYlQ`, pulled 2026-08-29) or from what is legible in their own photos.
Nothing was invented: no email, no license numbers, no founding year, no prices, no service list
beyond what reviews and photos evidence.

- Rating **4.9 × 137 Google reviews** — full display (hero chip + reviews section + JSON-LD).
- Hours are the GBP hours: Mon–Sat 9:30 AM – 7:00 PM, Sun 11:00 AM – 5:00 PM. **See call item #1.**
- Reviews quoted verbatim, first name + last initial, no dates: Joh, Hannah K., Mary O., Carleen G.
  The aggregate rating line is plain text, never quote-styled.
- Staff named only where a review names them: **Lynn (owner)**, Nina, Nancy, Carmen.
- Services limited to what reviews and photos evidence: manicures, gel manicures, gel removal,
  pedicures, plus french tips / ombré fades / accent nails (visible in their own photos).
  Deliberately NOT listed: facials, lash extensions, waxing — those appear only on scraped
  directory listings, not on anything the business published.
- "Gift certificates available" is read off a sign on the studio wall in their own GBP photo.

## Images — all their own (zero stock)

All ten GBP photos were pulled and inspected individually. Nine were used, cropped from the
full-resolution originals; no Unsplash or stock imagery appears anywhere on this build, so the
cross-site stock-image dedup sweep is a structural zero.

| File | Source | Notes |
|---|---|---|
| `img/studio.jpg` | owner GBP photo | hero + og:image; 16:9 crop of the salon floor |
| `img/room.jpg` | owner GBP photo | same frame, portrait crop with the pendant lamps |
| `img/lounge.jpg` | owner GBP photo | front seating nook |
| `img/polish.jpg` | owner GBP photo | polish rack, cropped to bottles only |
| `img/work-01.jpg` | owner GBP photo | glitter french tips |
| `img/work-02.jpg` | guest GBP photo | red gel almond set |
| `img/work-03.jpg` | owner GBP photo | white with magenta ombré tips |
| `img/work-04.jpg` | guest GBP photo | soft blue-grey on short natural nails — posted by Carleen G., the reviewer quoted at the top of the page |
| `img/work-05.jpg` | guest GBP photo | white with a lavender shimmer accent nail |
| `img/work-06.jpg` | guest GBP photo | sheer neutral on short natural nails |

Two of the ten GBP photos were rejected and are not on the site: one shot in a car interior
(car-maker badge prominent) and one where a second hand in frame could not be confirmed as an
adult's. Every used frame was cropped so that no identifiable person appears, and so that the
gas-station signage visible through the front window is outside the frame.

## Call items for Wilson

1. **The Monday contradiction (lead with this).** Their Google profile says **Monday 9:30–7**, but
   the lettering painted on their own front door says **"Open 6 days a week — TUES–SAT 9:30–7:00,
   SUNDAY 11:00–5:00"** (legible in their own interior photo). Third-party directories have picked
   up the closed-Monday version — salondiscover.com publishes "Monday: Closed" for them right now.
   So a customer's answer to "are they open Monday?" depends on which listing they land on. The
   demo currently follows Google; ask Lynn which is right and it gets fixed in a minute. This is a
   real revenue leak, not a nitpick.
2. **Lynn is the owner** — named explicitly in a review ("The owner, Lynn, goes over and above").
   Open with her name.
3. **The anti-plaza pole.** A reviewer wrote, word for word: *"This shop is cozy and personal. If
   you want a big, loud shop where nobody knows your name… this is not it!"* That line is the
   headline of the whole site. Every other nail salon in the county is selling volume; she is the
   only one who can credibly sell quiet. Tell her that is why the site looks the way it does.
4. **nailsonninth.com is unregistered** (RDAP: not found, 2026-08-29). Exact match to her business
   name, which is also her address. Free to grab today.
5. **No website at all.** The old `nails-on-ninth.business.site` link that several directories still
   send customers to returns a **404** — Google shut that product down. Anyone following those
   directory links hits a dead page.
6. **No online booking anywhere.** No Booksy, Fresha, Vagaro or Square listing exists for them, so
   an appointment-recommended studio is running entirely on phone tag. Worth raising as a phase-two
   upgrade, not a first-call pitch.
7. **Yelp fragmentation.** A separate Yelp listing carries 86 reviews and 98 photos — a whole second
   reputation pool she may not be watching.
8. **Framed certificates** hang on the wall by the manicure station in her own photo but are not
   readable; if they are licenses or training certificates, they are worth a credentials strip on
   the site.
9. Phone check passed: the number painted on the front door, the GBP number, and the number on this
   site all match — **(727) 289-9300**. No mismatch to work with here.

## Notes

Self-contained single `index.html` (inline CSS + JS), mobile-first. Scroll reveals are JS-gated
and the page is fully readable with JavaScript disabled. `prefers-reduced-motion` is respected.
Verified at 390px and 1440px with zero horizontal overflow; the hero stack clears the fold at
1440×900 and 1366×768.
