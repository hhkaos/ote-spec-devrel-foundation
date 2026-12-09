# OpenTechEvents Specification — DevRel Foundation Community Touchpoints

Slidev deck. English. Target **12 minutes** of content + Q&A.

**Cover:** OpenTechEvents Specification — *The events exist. The people exist. They don't find each other.*

**Agenda entry for GitHub Discussions:**
`A proposal for a fragmented tech event ecosystem — and a question for this group (15 min)`

The cover and the agenda entry do different jobs on purpose: the agenda is
read cold while scanning a list, so it is descriptive; the cover is read by
people already in the room, so it is sharp.

## Visual theme

Colours are lifted straight from `opentechevents.org`'s `:root` custom
properties, in [style.css](style.css):

| Token | Value | Used for |
|---|---|---|
| `--ote-accent` | `#2b5bd7` | primary — the O/T/E letters, publish, main CTA |
| `--ote-ok` | `#0f8a5f` | the feed, "find", valid states |
| `--ote-warn` | `#b06d00` | draft ribbon, "consume", the honest caveats |
| `--ote-ink` | `#10131a` | text, and the dark `events.json` panel |
| `--ote-line` | `#e3e6ea` | card borders |

The cover rebuilds the site's own motifs — OTE badge, draft ribbon, dark
`events.json` panel — rather than screenshotting the page. An alternative
cover using a full-bleed site screenshot is kept in
[covers/cover-screenshot.md](covers/cover-screenshot.md); it is not in use
because the screenshot is in Spanish and the ghosted page text fights the
headline.

**The croquis (slide 4) deliberately keeps its own warm sketch palette.** It
reads as a hand-drawn aside rather than a product slide, and forcing brand
blue onto it would flatten that.

**The spine — these four must keep saying the same thing:**

| Slide | Claim |
|---|---|
| Cover | the events exist, the people exist, they don't find each other |
| 5 | nobody did anything wrong — they still never met |
| 6 | no shortage of information: what's missing is interoperability **and** access |
| 7 | a shared format helps events reach more people through existing channels |
| 12 | organizers publish · platforms export · directories accept feeds **and publish one** |
| 12 | tell us what's missing · bring the idea to your community |

The problem section is a single long beat (4–5) and the thesis lands at 6.

The cover used to say *"we can't be strategic about events we can't
compare"*. That stopped being true of this deck when the comparison slide
was hidden for time — "compare" survived only as a subordinate clause on
slide 6, so the cover promised a problem the talk no longer develops. If
you ever un-hide *Where I ran out of spec*, the old subtitle becomes
available again.

Say **access**, never "accessibility" — this audience hears a11y.

Naming: **OpenTechEvents Specification** on the cover and at first mention
(slide 8), **OTE Spec** everywhere after.

```bash
npm install
npm run dev          # http://localhost:3030 — press `p` for presenter notes
npm run export       # PDF
npm run export:notes # speaker notes as PDF
```

## Running order

| # | Slide | Time | Note |
|---|-------|------|------|
| 1 | Title | 15s | Open with the "come break it" line in the notes |
| 2 | Where I'm coming from | 45s | The journey timeline. Scenery — do not walk it |
| 3 | That mapping problem | 60s | Community Builders + the directory. 1 click |
| 4 | Croquis: how we find out about events | ~2m | 11 clicks |
| 5 | Where event information gets lost | ~2.5–3m | **The centrepiece.** 6 clicks. Click 2 is the cuttable one |
| 6 | **Thesis**: interoperability *and* access | 45s | 1 click |
| 7 | Nobody has to lose for this to work | 50s | Mutual benefit. 7 clicks. Dwell on Directories and developers + Platforms |
| 8 | What OpenTechEvents is | ~2m | 3 clicks, the example grows |
| 9 | Publish once. Use the tools you prefer. | ~2m | 3 clicks. Click 3 is the direct-read path |
| 10 | It runs today | 75s | **LIVE DEMO SLOT** — eventos.wiki, 3 URLs |
| 11 | What it would take | 75s | 5 clicks. Platforms = biggest unlock, **not** a blocker — the eventos.wiki bridge |
| 12 | What I want from this room | 90s | Could the Foundation convene people across regions, and should it help drive and steward an effort like this? |
| 13 | Thank you | — | Photo, the three asks, and a QR to links.rauljimenez.info. **Leave it up for the whole Q&A** |
| 14 | Backup · “why not just…” | — | Q&A only. You stop at 13 |
| 15 | Backup · the awkward ones | — | Q&A only |

The two backup slides cost **no talk time** — you stop at *Thank you* and
only jump to them if a question lands. Keep them.

**Hidden** (`hide: true`, kept in the file): *Where I ran out of spec* — the
confwatch slide. Cut for time; its ask now lives in the "Tell us what's
missing" box on slide 12. Delete the `hide: true` line to bring it back.

**If short on time, cut in this order:** click 2 of slide 5 (the eight-platforms step clears itself anyway) → the live demo on 11 (keep the screenshot) → the second half of 9.

**Do not cut 7, 12 or 13.** 7 and 12 are what keep directory and platform people on your side, and 13 is the only slide where you ask for something concrete.

### The demo (slide 10)

One adopter, end to end — `eventos.wiki`, 167 events:

1. `opentechevents.org/?adopter=https://eventos.wiki/events.json#adopters`
2. `validator.opentechevents.org/?doc=https://eventos.wiki/events.json`
3. `tools.opentechevents.org/embed/?feed=https://eventos.wiki/events.json`

⚠️ **The adopter dialog is still in Spanish** even with the site switched to
EN — the chrome translates, the dialog doesn't. Verified 2026-12-07. Either
fix the i18n before the call, or run the demo from step 2 only, since the
validator and the widget are both English. Screenshots in `public/` are the
offline fallback either way.

## That floating arrow is not a bug

It is Slidev's `PresenterMouse`: with a presenter view open, your pointer is
broadcast over `sharedState.cursor` and every other connected client draws
it. `showPresenterCursor` defaults to **true**
(`state/storage.ts:57`, localStorage key `slidev-presenter-cursor`).

Toggle it off with the cursor button in the presenter toolbar, or switch
the style to **laser** in Settings — which may be worth keeping on purpose
for a remote talk. It never appears in the build or the PDF unless a
presenter session is connected.

## Fact-checks that bit

- The discovery tag is `type="application/ote+json"`, not `application/json`.
  Verified against techconf.es and eventos.wiki.
- Do **not** claim schema.org lacks attendance mode, tags, languages or
  pricing. It has `eventAttendanceMode`, `keywords`, `inLanguage`, `offers`.
- Do **not** claim schema.org has nothing for CFPs. `hasParticipationOffer`
  exists (Event → Offer, schemaorg issue #4495) — but it is in
  **pending.schema.org**, not core, and has no travel/accommodation detail.
- Do **not** list the **timezone** as something OTE adds. iCalendar has
  `TZID` + `VTIMEZONE`; schema.org has `scheduleTimezone`, explicitly IANA,
  on `Schedule` (reachable from `Event.eventSchedule`). OTE requires it on
  every event instead of accepting a bare offset — a design choice, not a
  gap. RSS is the only one that really lacks it (RFC 822 offsets only).
- Do **not** say "schema.org has no feed". `DataFeed` and `ItemList` are
  both in core. The real gap is conventions, not vocabulary: no discovery,
  no agreed freshness or coverage signal, no validation contract — which is
  exactly what iCalendar and RSS settled and what OTE borrows.

Issue opened upstream: OpenTechEvents/opentechevents-spec#66.

**Also worth raising:** `opentechevents.org/prior-art` claims a CFP is
something OTE adds, and the field table marks `cfp → None`. With
`hasParticipationOffer` pending, that is no longer accurate. Fixing it on
the site before the talk is cheap, and it is exactly the kind of correction
that makes the "come break it" invitation credible.

## The platform framing

Do **not** say platforms are "the bottleneck". `eventos.wiki` already routes
around them: a community links its Meetup or Luma account, eventos.wiki
syncs the events and re-publishes them as OTE. The closed platform never has
to cooperate.

So platforms are the biggest single *unlock* — one export checkbox brings
thousands of organizers at once — but nothing is blocked on them. Saying
"bottleneck" hands the room a reason to conclude this can't work until
Meetup moves, which isn't true.

The honest gap, and worth volunteering before anyone asks: imported events
are thinner than OTE (no CFP, eligibility, licence, translations), and
there is no good way yet for the organizer to top one up. Viable, not built.

## Dates in the example feed

The cover panel and slide 8 share one example event:

| Field | Value |
|---|---|
| `startDate` | `2027-03-18T18:30` (a Thursday evening) |
| `cfp.closesAt` | `2027-02-12` — five weeks *before* the event |

They used to be `2026-06-11` / `2026-07-15`, which closed the CFP a month
after the event had already happened, and both sat in the past. If the talk
slips far enough that these look stale, bump both — and keep the CFP
deadline before the start date.

## Assets in `public/`

| File | Source |
|---|---|
| `cb-directory.png` | your screenshot of directory.communitybuilders.dev |
| `community-journey.png` | your community timeline diagram |
| `confwatch.png` | confs.rauljimenez.info (hidden slide only) |
| `demo-adopter.png` · `demo-validator.png` · `demo-widget.png` | the three demo URLs, captured 2026-12-07 |
| `avatar.png` | links.rauljimenez.info/images/avatar@2x.png |
| `qr-links.png` | generated with `npx qrcode -o public/qr-links.png -t png "https://links.rauljimenez.info/"` |

Re-generate the QR if that URL ever changes — and scan it with a phone once
before the call, from the actual projected size.

## Still needed from you

1. **A real miss of your own** for slide 5 — one event where Esri or a
   community you run failed to reach an audience it could have. One concrete
   number buys more than any diagram.
   *(The ~70 conferences / 200+ monthly meetups figures on slide 3 are
   yours — worth a sanity check against the directory before the call.)*
2. **Confirm the career numbers** on slide 2 (26 years / 16 communities /
   9 founded / 10+ led) — read off your diagram, worth a second look.
3. The confwatch slide is hidden for time. If the Q&A turns to "what's
   actually missing from the spec", un-hide it — it is the worked example.

## After the call

Post the deck and the open questions in the Touchpoints GitHub Discussions thread. The async thread is worth more than the 12 minutes.
