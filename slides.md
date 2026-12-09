---
theme: default
title: 'OpenTechEvents Specification'
info: |
  OpenTechEvents Specification — DevRel Foundation Community Touchpoints.
  The events exist. The people exist. They don't find each other.
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: fade
mdc: true
layout: none
fonts:
  sans: Inter
  mono: JetBrains Mono
---

<div class="ote-cover">
<div class="ote-cover-left">
<div class="ote-cover-chips">
<span class="ote-badge">OTE</span>
<span class="ote-draft">Open specification · Draft 0.x</span>
</div>
<h1 class="ote-wordmark"><span class="hl">O</span>pen<span class="hl">T</span>ech<span class="hl">E</span>vents<span class="ote-spec-word">Specification</span></h1>
<p class="ote-tagline">The events exist.<br>The people exist.<br>They don't find each other.</p>
<p class="ote-byline">Raúl Jiménez Ortega | <a href="https://www.esri.com/en-us/arcgis/products/develop-with-arcgis/overview">DevRel Lead @ Esri</a> <br>DevRel Foundation · Community Touchpoints</p>
</div>
<div class="ote-cover-right">
<div class="ote-panel">
<div class="ote-panel-bar"><span class="dot"></span><span class="dot"></span><span class="dot"></span><span class="ote-panel-name">events.json</span></div>
<pre class="ote-panel-code"><span class="p">{</span>
  <span class="k">"specVersion"</span><span class="p">:</span> <span class="v">"0.6.0"</span><span class="p">,</span>
  <span class="k">"name"</span><span class="p">:</span> <span class="v">"PyAlmería — Intro to async/await"</span><span class="p">,</span>
  <span class="k">"startDate"</span><span class="p">:</span> <span class="v">"2027-03-18T18:30"</span><span class="p">,</span>
  <span class="k">"timezone"</span><span class="p">:</span> <span class="v">"Europe/Madrid"</span><span class="p">,</span>
  <span class="k">"attendanceMode"</span><span class="p">:</span> <span class="v">"hybrid"</span><span class="p">,</span>
  <span class="k">"tags"</span><span class="p">:</span> <span class="p">[</span><span class="v">"python"</span><span class="p">,</span> <span class="v">"async"</span><span class="p">],</span>
  <span class="k">"languages"</span><span class="p">:</span> <span class="p">[</span><span class="v">"es"</span><span class="p">],</span>
  <span class="k">"cfp"</span><span class="p">:</span> <span class="p">{</span> <span class="k">"closesAt"</span><span class="p">:</span> <span class="v">"2027-02-12"</span> <span class="p">},</span>
  <span class="k">"license"</span><span class="p">:</span> <span class="v">"CC-BY-4.0"</span>
<span class="p">}</span></pre>
</div>
<p class="ote-panel-caption">opentechevents.org</p>
</div>
</div>

<style>
.ote-cover {
position: absolute; inset: 0;
display: grid; grid-template-columns: 1.08fr 1fr; gap: 2.6rem;
align-items: center; padding: 0 3rem;
background: radial-gradient(70rem 34rem at 2% -8%, var(--ote-accent-soft) 0%, rgba(234,240,254,0) 62%), var(--ote-bg);
}
.ote-cover::before {
content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 6px;
background: var(--ote-accent);
}
.ote-cover-chips { display: flex; align-items: center; gap: .7rem; margin-bottom: 1.8rem; }
.ote-cover .ote-badge { width: 42px; height: 42px; font-size: 13px; }
.ote-wordmark {
font-size: 3.3rem; line-height: 1.04; font-weight: 800;
letter-spacing: -0.035em; color: var(--ote-ink); margin: 0;
}
.ote-wordmark .hl { color: var(--ote-accent); }
.ote-spec-word { display: block; font-weight: 300; color: var(--ote-ink-soft); }
.ote-tagline {
margin-top: 1.4rem; font-size: 1.42rem; font-weight: 500;
color: var(--ote-ink); max-width: 34ch; line-height: 1.34;
border-left: 3px solid var(--ote-accent); padding-left: .8rem;
}
.ote-byline { margin-top: 2.2rem; font-size: .76rem; color: var(--ote-ink-faint); line-height: 1.65; }
.ote-panel {
background: var(--ote-bg-dark); border-radius: var(--ote-radius);
box-shadow: 0 24px 60px -24px rgba(16,19,26,.45); overflow: hidden;
}
.ote-panel-bar {
display: flex; align-items: center; gap: .4rem;
padding: .55rem .85rem; border-bottom: 1px solid rgba(255,255,255,.08);
}
.ote-panel-bar .dot { width: 8px; height: 8px; border-radius: 50%; background: #3a4154; }
.ote-panel-name {
margin-left: .55rem; font-family: var(--slidev-code-font-family, ui-monospace, monospace);
font-size: .7rem; color: #8b93a5;
}
.ote-panel-code {
margin: 0; padding: .95rem 1rem;
font-family: var(--slidev-code-font-family, ui-monospace, monospace);
font-size: .62rem; line-height: 1.8; color: #c9d1e1;
white-space: pre; overflow: hidden;
}
.ote-panel-code .k { color: #8fb0fb; }
.ote-panel-code .v { color: #6fd3a3; }
.ote-panel-code .p { color: #6f7787; }
.ote-panel-caption { margin-top: .85rem; text-align: center; font-size: .7rem; color: var(--ote-ink-faint); }
</style>

<!--
TIMING TARGET: 12 minutes of content. Slides marked [CUT] can be dropped live if short on time.

Opening line, do not read the slide:
"Somewhere right now a community is running exactly the event one of you
would have gone to, and you will never hear about it. Not because anyone
hid it — everybody published, everybody searched. I want to talk about why
that keeps happening, and about a draft spec that might help. It's at 0.6,
still breakable, and this is exactly the room that should break it."

The subtitle is a PROBLEM, not a promise. Slide 5 is where you pay it off —
do not spend the punchline here.

The JSON on the cover is doing quiet work: before you say a word, the room
has seen that an OTE event is seven readable lines, and that it carries
tags, languages, attendance mode and a CFP deadline. Those are the fields
slide 5 says you tag by hand.
-->

---
layout: default
---

# Where I'm coming from

<div class="text-sm ote-faint -mt-1 mb-4">
In tech communities since <strong class="text-[color:var(--ote-ink)]">1999</strong> · <strong class="text-[color:var(--ote-ink)]">12 years</strong> doing DevRel · <strong class="text-[color:var(--ote-ink)]">Developer Relations Lead</strong> at Esri
</div>

<img src="/community-journey.png" class="journey" alt="Timeline of community involvement from 1999 to today" />

<style>
.journey {
width: 100%;
max-height: 382px;
object-fit: contain;
border: 1px solid var(--ote-line);
border-radius: var(--ote-radius);
}
</style>

<!--
~45 SECONDS. Do NOT walk this chart. It is scenery, not content — the room
reads "this person has been doing this a long time" in two seconds and that
is the entire job of the slide.

Say one sentence over it and move on. Something like: "I've been in and
around tech communities since 1999 — sixteen of them, nine I helped start.
I am not a standards person. I'm a DevRel person who ended up with a
mapping problem."

If you feel the urge to explain a row, you are over time already.
-->

---
layout: two-cols
layoutClass: gap-6
---

# Mapping the Problems

<ul class="mapping-context">
  <li >Since 2024 I lead <strong>Community Builders</strong>,  a meta-community that brings together community leaders running tech communities in Spain.</li>
  <li v-click="1">We're building an open directory of them: <a href="https://directory.communitybuilders.dev/en/" target="_blank" rel="noopener">directory.communitybuilders.dev</a></li>
  <li v-click="1">But the directory is a means, not an end. We identify communities to find their <strong>leaders</strong> and invite them to join us and share the main problems and challenges that concern them so we can work together to address them.</li>
</ul>

<div v-click="2">
  <div class="mapping-challenge" :class="{ 'mapping-emphasis': $clicks >= 4 }">
    Over the past two years, <strong>most of them</strong> have mentioned that one of the challenges they face is <span v-click="3"><strong class="mapping-key-phrase">reaching new people so they can learn about their events and communities</strong>.</span>
  </div>
</div>

<div v-click="4" class="mt-4 text-sm ote-warn">
Spain is one mid-sized country. Now multiply this by every country on the call.
</div>

::right::

<div class="mt-6">
<div class="ote-shot" v-click="1"><a href="https://directory.communitybuilders.dev/en/" target="_blank" rel="noopener">
<img src="/cb-directory.png" alt="Tech Communities in Spain — map of 346 in-person and hybrid communities" /></a>
</div>
<div v-click="4" class="mapping-events mapping-emphasis">
  <div>Spain alone:</div>
  <div class="mapping-event-counts">
    <span><strong>~70</strong> major conferences a year</span>
    <span><strong>+</strong><br></span>
    <span><strong>200+</strong> meetups a month</span>
  </div>
</div>
</div>

<style>
.mapping-context {
  margin: 0.9rem 0;
  padding-left: 1.15rem;
  color: var(--ote-ink-soft);
  font-size: 0.875rem;
  line-height: 1.4;
}
.mapping-context li + li { margin-top: 0.55rem; }
.mapping-context li::marker { color: var(--ote-accent); }
.mapping-challenge, .mapping-events {
  border: 1px solid var(--ote-line);
  border-radius: var(--ote-radius);
  padding: 0.55rem 0.8rem;
  font-size: 0.875rem;
  line-height: 1.4;
  transition: background-color 180ms ease, border-color 180ms ease;
}
.mapping-events { margin-top: 0.75rem; text-align: center; }
.mapping-event-counts {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: end;
  gap: 0.5rem;
}
.mapping-event-counts strong {
  display: block;
  font-size: 1.75rem;
  line-height: 1.1;
}
.mapping-emphasis {
  background-color: var(--ote-accent-soft);
  border-color: var(--ote-accent);
}
.mapping-emphasis .mapping-key-phrase,
.mapping-emphasis .mapping-event-counts strong { color: var(--ote-accent-ink); }
.ote-shot {
max-height: 340px;
overflow: hidden;
-webkit-mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
border: 1px solid var(--ote-line);
border-radius: var(--ote-radius);
box-shadow: 0 18px 44px -22px rgba(16,19,26,.4);
}
.ote-shot img { display: block; width: 100%; }
</style>

<!--
~60 SECONDS.

People will assume Community Builders is a directory play. Kill that in the
first sentence: the directory is how we FIND the leaders. The point is the
room we put them in.

Two of the problems that room keeps landing on: nobody can see each other's
events, and nobody has a clean way to work with companies like ours. OTE
came out of the first one.

ON THE CLICK — this is what earns the rest of the talk from an international
audience. Spain is not special here. Every one of them has the same mess at
home, and no one has counted it. Then move straight into the next slide.
-->

---
layout: full
class: '!p-0 croquis-slide'
---

<div class="h-full w-full flex items-center justify-center">
<Croquis />
</div>

<style>
.croquis-slide { background: #fffaf0 !important; }
</style>

<!--
~2 MINUTES. 11 clicks. Keep moving.

CLICK 0 — Since the early 2000s: local groups, then more meetups and more
conferences. Growth and diversification.

CLICK 1 — COVID. Cancellations and postponements, then a fast move online.
Hybrid events already existed. As in-person events returned, all three
formats continued side by side: in person, online, and hybrid.
Nothing collapsed back.

CLICK 2 — The standards already exist.

CLICK 3 — iCalendar lets you subscribe to dates.

CLICK 4 — RSS carries updates.

CLICK 5 — Schema.org is what search engines and directory scrapers read.

CLICK 6 — Each solves a different piece, none of them describes a
community's events on its own, and adoption is patchy.

CLICK 7 — Where it actually lives. These three sources coexist every day.

CLICK 8 — Conference websites. One per event. A few publish schema.org.
Most offer a mailing list and a social account to follow per conference.

CLICK 9 — Directories. Some ask you to fill out a web form, open a GitHub
issue, or send an email. The required fields vary. Some directories scrape
event listings, so first the organizer has to figure out whether their
events are already listed and how to get them included if they aren't.
Doing that across directories takes time, and it's often hard to tell
how many people a listing will reach or whether the effort is worthwhile.

CLICK 10 — Platforms like Meetup, Eventbrite, Sessionize and Luma are growing.
They are mostly closed, with no open API to read the events back out.

CLICK 11 — the question. Let it sit for a beat before you answer it:
who has time to find, evaluate and subscribe to all of that, for every
conference they might care about? Nobody does. The information is out
there; the experience is broken.

That last sentence hands off into the constellation slide.
-->

---
layout: full
class: '!px-8 !py-5'
---

# Where event information gets lost

<FlowGraph />

<!--
~2.5–3 MINUTES. The centrepiece. 6 clicks. Talk to the picture, never read it.

BASE — "Every tech event happening right now. Blue dots are meetups, orange
ones conferences. Nobody anywhere actually has this picture."

CLICK 1 — the directories arrive as overlapping shaded areas, each with its
rule. Two things to point at, in this order:
 · Dots that sit INSIDE an area but stay pale: physically in the region, not
   in the directory. A meetup inside a conferences-only calendar is not
   listed — it just looks like it is.
 · The ringed dots in the overlaps: the handful everyone already knows,
   listed in two directories at once. "Visibility compounds for the events
   that already had it."
Say the rules are reasonable. Everyone here knows or runs one of these.

CLICK 2 — what it costs Ana to be in the picture at all. Point at the fan on
her node: that is one meetup night, posted eight times by hand. The names
are underneath — do not read them out, the count is the point.

Then follow the two dashed arrows: she also has to ask each directory to
list her, one at a time. And the third is crossed out — EuroTech is
conferences only, so she cannot even apply. She did everything right and
still cannot get into one of the three.

This step clears itself when you move on; it is the cuttable one if you are
over time.

CLICK 3 — LUCIA, attendee. Everything she cannot see goes pale. One
directory, plus two meetups she heard about by word of mouth. Ana's Rust
meetup lights up red: exactly her query, and in none of it.

CLICK 4 — OMAR, speaker. Different directories, so a different slice.
Marco's conference covers travel and Omar never saw it.

CLICK 5 — HANA, sponsor. Narrower still. The communities she wants to back
are too small for any directory to carry.

CLICK 6 — the line. Let it sit:
"Nobody did anything wrong. They still never met."

Then the handoff: that is not a directory problem. It's a format problem.
-->

---
layout: default
class: px-16
---

# There is no shortage of information about events.

<div class="text-3xl font-semibold mt-3">It needs to be easier to <span class="ote-accent">share, find, reuse, and update</span>.</div>

<div class="grid grid-cols-2 gap-6 mt-10 text-sm">

<div class="ote-card p-5" v-click="1">
<div class="text-xs uppercase tracking-wide ote-warn mb-2">Access &amp; Collaboration</div>
<div class="text-base font-semibold mb-2">Easy to fetch, with clear terms for reuse.</div>
<ul class="opacity-70 space-y-1 list-disc list-outside pl-4">
<li>A <strong>stable feed and update timestamps</strong> help directories keep listings current.</li>
<li>An <strong>explicit data license</strong> clarifies permitted uses.</li>
<li>A <strong>feedback destination</strong> tells readers where to report errors or improvements to the publisher.</li>
</ul>
</div>

<div class="ote-card p-5" v-click="2">
<div class="text-xs uppercase tracking-wide ote-accent mb-2" >Interoperability</div>
<div class="text-base font-semibold mb-2">Event details that anyone can reuse.</div>
<ul class="opacity-70 space-y-1 list-disc list-outside pl-4">
<li>Schema.org gives events a common vocabulary. Details like speaker travel support need <strong>more specific fields</strong>.</li>
<li>1:1 mappings -> apps <strong>import shared fields directly</strong>.</li>
<li>Shared IDs to spot <strong>duplicates across sources</strong>.</li>
</ul>
</div>

</div>

<div v-click="3" class="mt-9 text-xl text-center">
A venue change should reach <strong>every user, app, and directory</strong> that picked up the event.
</div>

<!--
~45 SECONDS. The thesis, and it now arrives earned — the room has just
watched the problem happen to three different people.

CLICK 1 — A platform can add Schema.org markup when an organizer publishes
an event. On an independent event site, the organizer needs a way to add it
and a reason to do so. Google documents how the markup can help people find
events in Search. A directory can map Schema.org's name to its own Event Title
field and fill it in automatically. It can still ask the organizer to choose
from its own topic categories. Think of Omar, who needs to know whether the
conference covers his travel. That takes a more specific field.

If two volunteers list the same conference under different titles, both can
link to the organizer's page for that edition. Agree on which reference to
reuse, what counts as a separate occurrence, and how to keep track of where
each listing came from. Without a shared reference, title, date and venue can
suggest a match for someone to review before merging.

CLICK 2 — A stable feed gives directories one place to check for updates.
The feed's updatedAt records when it was generated. An event's own updatedAt,
when present, records when its data last changed. Directories can compare
versions to tell whether, for example, the venue changed. An optional push
service could alert subscribers to check the feed sooner.

A data license clarifies how the data can be reused. If a reader spots a
wrong venue or a stale date, the contributing field can point to where they
can report it to the publisher of that record.

Do not say "accessibility" out loud to this room — they will hear a11y.
Say access and collaboration.

CLICK 3 — If Priya spots the wrong venue in a feed, she can report it to
the publisher. Once the publisher fixes it, each directory can pick up the
correction the next time it reads the feed. Lucia sees the new venue in the
directory she already uses.

Then: who benefits when that works?
-->

---
layout: default
class: px-14
---

# Nobody has to lose for this to work

<div class="text-base opacity-70 -mt-1 mb-6">Everyone in this chain wants the same thing: events that get found, filled and supported.</div>

<div class="grid grid-cols-3 gap-4 text-sm">

<div class="ote-card p-4" v-click="1">
<div class="font-semibold mb-1">Attendees</div>
<div class="opacity-70">Discover more events that match your interests. Choose the tools that work best for you.</div>
</div>

<div class="ote-card p-4" v-click="2">
<div class="font-semibold mb-1">Organizers</div>
<div class="opacity-70">Publish once and reach more people through directories and calendars. Update event details at the source.</div>
</div>

<div class="ote-card p-4" v-click="3">
<div class="font-semibold mb-1">Speakers</div>
<div class="opacity-70">Find conferences and communities where your talk fits. Check CFP deadlines and what support speakers can expect.</div>
</div>

<div class="ote-card p-4" v-click="4">
<div class="font-semibold mb-1 ">Directories and developers</div>
<div class="opacity-70">Import events and build tools with a shared format. Publish curated feeds that others can reuse.</div>
</div>

<div class="ote-card p-4"  v-click="5">
<div class="font-semibold mb-1 ">Platforms</div>
<div class="opacity-70">Offer an open feed export that other tools can read. Help your organizers reach new audiences through directories and calendars.</div>
</div>

<div class="ote-card p-4" v-click="6">
<div class="font-semibold mb-1">Sponsors</div>
<div class="opacity-70">Discover communities that align with your goals. Compare event topics, locations, and formats before reaching out.</div>
</div>
</div>


<div class="mt-7 text-lg text-center" v-click="7">
So the answer isn't another directory. It's a <strong>format</strong> everyone can speak.
</div>

<!--
~50 SECONDS. The political slide, now stated as a gain rather than a defence.

The old version of this slide said "we don't need more directories", which
is true but lands as a complaint. This says the same thing by showing that
nobody in the chain has to give anything up.

For Speakers, name travel and accommodation coverage as examples. The CFP
page may also describe whether the organizers offer mentoring.

SPEND YOUR TIME ON THE LAST TWO BOXES. Everyone in this room knows, runs or
depends on a directory or a platform, and they are the ones who will wonder
whether this is aimed at them:
 · Directories: today ingestion means scraping and repair. With a format it
   becomes a fetch. And whatever they curate can travel further, because
   they can publish it back out.
 · Platforms: an export is not a leak. It is how a platform stops being a
   dead end and starts being infrastructure other people build on.

ON THE CLICK, land it and move straight into the solution:
"The answer isn't another directory. It's a format everyone can speak."

EVERYONE is the operative word — do not let it shrink to directories. The
shortest path in the whole picture has no directory in it at all: an
organizer publishes a feed, and someone who cares subscribes to it
directly. A format that only tools can speak would have missed that.
-->

---
layout: default
class: px-14
---

# What OpenTechEvents is

<div class="text-xs ote-faint -mt-2 mb-3">An open data spec, not a platform. Two parts borrowed, one part new.</div>

<div class="grid grid-cols-2 gap-x-6 gap-y-2 items-start text-xs">

<div v-click="1" class="ote-card p-3">
<div class="font-mono text-xs ote-faint mb-1">from iCalendar + RSS</div>
<div class="font-semibold text-sm">A feed you can actually subscribe to</div>
<div class="opacity-70 mt-0.5">schema.org can <em>describe</em> a list — <code>DataFeed</code>, <code>ItemList</code>. What it never settled is the operational part: how you find it, how you know it changed, what window it claims to cover. ICS and RSS settled that decades ago.</div>
</div>

<div v-click="1">

```html
<link rel="alternate"
      type="application/ote+json"
      href="/events.json"
      title="Open Tech Events feed">
```

<div class="text-[0.6rem] opacity-60 mt-1.5">Same pattern as RSS autodiscovery. Nothing to register.</div>

</div>

<div v-click="2" class="ote-card p-3">
<div class="font-mono text-xs ote-faint mb-1">from schema.org/Event</div>
<div class="font-semibold text-sm">The vocabulary, close to 1:1</div>
<div class="opacity-70 mt-0.5">Serialising an OTE event to schema.org is <em>“a rename, not a redesign”</em> — so search engines get it for free.</div>
</div>

<div v-click="2" class="row-span-2">

<ExampleGrow />

<div class="text-[0.6rem] opacity-60 mt-1.5">
Everything in <span class="text-[#8fb0fb]">blue</span> already exists in schema.org/Event.<span v-click="3"> <span class="text-[#b08a4e] font-semibold">The amber lines have no field there.</span></span>
</div>

</div>

<div v-click="3" class="ote-card p-3 !border-[#2b5bd7]">
<div class="font-mono text-xs ote-accent mb-1">what neither of them had</div>
<div class="font-semibold text-sm">The parts a community event needs</div>
<div class="opacity-70 mt-0.5">Who may attend · a data licence on the data itself · translations · where it came from and how to fix it · and CFP detail down to whether travel is covered.</div>
</div>

</div>

<style>
.slidev-layout pre { font-size: .6rem !important; line-height: 1.55 !important; padding: .7em .85em !important; margin: 0 !important; }
</style>

<!--
~2 MINUTES. 3 clicks, and the example grows with them.

OPEN HONESTLY: almost nothing here is new. The work was deciding what to
borrow.

CLICK 1 — distribution, from iCalendar and RSS. A feed at a URL you own,
found with one line in your head. Same pattern as RSS autodiscovery:
nothing to register, no account, no server. A static file is enough.

BE PRECISE HERE. schema.org CAN describe a list of events — DataFeed and
ItemList are both in core. What it never settled is the operational part:
no discovery convention, no agreed way to say when the feed last changed or
what window it claims to cover, and no validation contract. ICS and RSS
settled all of that decades ago. The gap is conventions, not vocabulary —
and if you say "schema.org has no feed" somebody will correct you.

CLICK 2 — vocabulary, from schema.org/Event. The spec's own words:
serialising an OTE event to schema.org is "a rename, not a redesign".
Point at the JSON: attendance mode, tags, languages, status, organizers —
all of that already exists in schema.org. OTE did not invent it and should
not have.

CLICK 3 — the amber lines appear inside the same example. Do not read them
out; point at the colour and say what the colour means: everything blue is
already schema.org, everything amber is what core schema.org has no answer
for. An explicit IANA timezone, who may attend, a data licence on the data
itself, translations, provenance and corrections, and CFP detail down to
whether travel is covered.

BE CAREFUL WITH THE CFP CLAIM. schema.org has a PENDING property called
hasParticipationOffer (domain Event, range Offer) that covers calls for
proposals. Pending is not core: unstable, and not consumed by the big
search engines. If someone raises it — and in this room someone might —
agree immediately, say it is pending rather than core, and note that it
carries no travel or accommodation detail. Backup slide has the long
version. Never defend a claim you have not checked.

Say the draft status out loud: 0.6, fields can still change. That is the
invitation, and it sets up the ask.

IF SOMEONE ASKS "why not just schema.org?" — that is the right question and
the answer is on this slide: vocabulary without distribution. Backup slide
has the short version.
-->

---
layout: default
---

# Publish once. Use the tools you prefer.

<LoopDiagram />

<!--
~2 MINUTES. 3 clicks.

BASE — Ana publishes one feed and decides what goes in it. The feed can
live on her domain or on a platform she uses. Ana is the authority on her
event details wherever the feed is hosted.

CLICK 1 — iCalendar, RSS and schema.org are GENERATED from it, not retyped.
This is the sentence to land: she never had to choose between standards.
She got all three, and she maintains none of them.

CLICK 2 — who is on the other end, and name them as the people from earlier:
Lucia the attendee, Omar the speaker, Hana the sponsor, Priya's directory,
plus bots, newsletters, search, and a widget on Ana's own site. Then the
part that matters most to them: they consume it IN THE TOOLS THEY ALREADY
USE. Lucia subscribes in her calendar app. Omar reads RSS. Google reads the
JSON-LD. They can use the generated formats with tools that already support
them.

CLICK 3 — tools that support OTE can read the feed directly to use the
richer event data. Priya's directory does that. So does a bot. If your
current tool reads only the exports, you may need to use or install a
compatible tool to access fields available only in the OTE feed.

People can start with the calendar, reader, or directory they already use.
Over time, they'll see whether a new tool helps them enough to add it or
switch. Different people may make different choices.

(The "a directory can also publish its own feed" idea used to live here. It
is now on "What it would take", where it belongs — it is an ask, not a
mechanism.)
-->

---
layout: default
class: px-12
---

# It runs today

<div class="text-xs ote-faint -mt-2 mb-3">One real adopter, end to end: <a href="https://eventos.wiki" target="_blank" rel="noopener">eventos.wiki</a> — a directory with <strong>167 events</strong> in its feed.</div>

<div class="grid grid-cols-3 gap-4 text-xs">

<div v-click="1">
<div class="ote-shot"><img src="/demo-adopter.png" alt="The adopter view for the eventos.wiki feed" /></div>
<div class="mt-2"><strong>1 · The feed, described</strong></div>
<div class="opacity-70">167 events, spec 0.6.0, CC-BY-4.0, last updated — read straight from the file.</div>
</div>

<div v-click="2">
<div class="ote-shot"><img src="/demo-validator.png" alt="The validator checking the eventos.wiki feed" /></div>
<div class="mt-2"><strong>2 · Anyone can check it</strong></div>
<div class="opacity-70">Paste a URL, get a verdict. Same code the CLI and CI use.</div>
</div>

<div v-click="3">
<div class="ote-shot"><img src="/demo-widget.png" alt="The embeddable widget rendering the feed" /></div>
<div class="mt-2"><strong>3 · Anyone can render it</strong></div>
<div class="opacity-70">One <code>&lt;script&gt;</code> tag and one element. Calendar and RSS generated from the same file.</div>
</div>

</div>

<div v-click="4" class="mt-5 text-sm">
<strong>9</strong> feeds published · <strong>16</strong> working tools · and it is nearly all one country.
<span class="ote-warn">That's the honest status, not a soft launch.</span>
</div>

<style>
.ote-shot { max-height: 210px; overflow: hidden; border: 1px solid var(--ote-line); border-radius: 8px; box-shadow: 0 10px 28px -16px rgba(16,19,26,.4); }
.ote-shot img { display: block; width: 100%; }
</style>

<!--
~75 SECONDS. LIVE DEMO SLOT. The three screenshots are the fallback — use
them if the network is bad or you are over time.

If you do it live, these three URLs, in this order, and nothing else:

1. opentechevents.org/?adopter=https://eventos.wiki/events.json#adopters
   "This is a real directory's feed, described by the file itself: 167
   events, spec version, licence, when it last changed. Nobody typed that
   summary — it is read from the feed."

2. validator.opentechevents.org/?doc=https://eventos.wiki/events.json
   "And anyone can check it. Same code the CLI and CI use."

3. tools.opentechevents.org/embed/?feed=https://eventos.wiki/events.json
   "One script tag, one element, and that feed is on your site — as a
   calendar, a list or cards."

⚠️ The adopter dialog on opentechevents.org is still in Spanish even with
the site switched to EN. Either get that fixed before the call or stay on
the validator and the widget, which are both English.

CLICK 4 — ground it, and do not oversell: nine feeds, sixteen working
tools, and almost all of it in one country. Small, working, and it needs to
not be only Spain.
-->

---
layout: default
class: px-14
---

# What it would take

<div class="text-xs ote-faint -mt-2 mb-5">Three moves, and they are not equally hard.</div>

<div class="grid grid-cols-3 gap-6 text-sm">

<div v-click="1">
<div class="text-xs uppercase tracking-wide ote-accent mb-2">Organizers</div>
<div class="font-semibold text-base mb-2">Publish a feed</div>
<ul class="opacity-75 space-y-1 list-disc list-inside">
<li>In beta today (<strong>experimental</strong>)</li>
<li>Draft a feed from your event page with an <strong>agent skill</strong></li>
<li>Or create it with the <strong>web editor</strong></li>
<li>We're learning from real events</li>
</ul>
</div>

<div v-click="2">
<div class="text-xs uppercase tracking-wide ote-warn mb-2">Platforms</div>
<div class="font-semibold text-base mb-2">Add an export</div>
<ul class="opacity-75 space-y-1 list-disc list-inside">
<li>Meetup · Luma · Eventbrite · Sessionize · bevy · etc</li>
<li>Thousands of organizers, none of them writing JSON</li>
<li class="ote-warn font-semibold">The biggest single unlock</li>
</ul>
</div>

<div v-click="3">
<div class="text-xs uppercase tracking-wide ote-ok mb-2">Directories</div>
<div class="font-semibold text-base mb-2">Accept feeds. Publish one.</div>
<ul class="opacity-75 space-y-1 list-disc list-inside">
<li>Support an OTE feed URL</li>
<li>Stays in sync on its own</li>
<li>Then publish your own</li>
<li>And read each other's</li>
</ul>
</div>

</div>

<div class="grid grid-cols-2 gap-4 mt-7 text-sm">

<div v-click="4" class="ote-card p-4">
<div class="font-semibold mb-1">And it doesn't have to wait for them</div>
<div class="opacity-75"><a href="https://eventos.wiki" target="_blank" rel="noopener">eventos.wiki</a> already does this: a community links its Meetup or Luma account, eventos.wiki <strong>syncs the events and re-publishes them as OTE</strong>. A directory that also publishes can carry the organizers who will never publish anything themselves.</div>
</div>

<div v-click="5" class="ote-card p-4 !border-[#b06d00]">
<div class="font-semibold mb-1 ote-warn">Open question</div>
<div class="opacity-75">What those platforms hold is thinner than OTE (e.g: no CFP, no eligibility, no licence, no translations). <strong>How does the organizer top up an imported event?</strong> Viable, not built. That is a real gap, and it's on the list.</div>
</div>

</div>

<!--
~60 SECONDS. 4 clicks. One sentence per column, then stop.

ORGANIZERS — publishing with these tools is in experimental beta. You can
draft a feed from an event page with the agent skill or create one with the
web editor. Review the feed before publishing. Trying this with real events
is teaching us where the tools help and where organizers need more support.

PLATFORMS — the biggest single unlock, but NOT a blocker, and the
distinction matters. Most organizers will never write JSON and should not
have to; one export checkbox would bring thousands of them at once. Several
people in this room have relationships with these platforms, and that
introduction is worth more than a pull request. But nothing waits on it —
see click 4.

DIRECTORIES — two asks. A feed URL instead of a form, so listings stay in
sync instead of rotting. And then publish your own.

CLICK 4 — the obvious hole in the plan is "what if the platforms never move,
and most organizers never publish?" The answer already exists and is
running: eventos.wiki lets a community link its Meetup or Luma account,
syncs the events, and re-publishes them as OTE. The closed platform does
not have to cooperate. The community routes around it.

CLICK 5 — and the honest gap, which you should volunteer rather than be
asked about. What Meetup or Luma holds is thinner than OTE: no CFP, no
eligibility, no licence, no translations. So an imported event arrives
incomplete, and there is no good way yet for the organizer to top it up.
Viable, not built.

That is a genuinely unsolved problem, and saying so here is what makes the
next slide's "tell us what's missing" sound like an invitation instead of a
formality.
-->

---
layout: two-cols
layoutClass: gap-6
hide: true
---

# Where I ran out of spec

<div class="text-sm space-y-3 mt-4">

<div>I had to compare 86 conferences for work. <strong>OTE 0.6 carries some of what I needed</strong> — tags, languages, attendance mode, the CFP window, whether travel and accommodation are covered.</div>

<div>The rest I invented, in my own corner, where it helps nobody else:</div>

<div class="font-mono text-xs opacity-80 leading-relaxed">audience: · industry: · format: · lang: ·<br>ecosystem: · reach: · region:</div>

<div v-click>
And one I think is genuinely missing: a <strong>sponsor prospectus</strong> — a link and a few numbers, so an organisation can judge an event without emailing anyone to ask.
</div>

<div v-click class="border-l-4 border-[#2b5bd7] pl-3">
OTE allows extra fields on purpose, and they <strong>graduate into the core</strong> when real feeds show people actually using them.<br>
<span class="opacity-70">So the question isn't whether the spec is finished.</span>
</div>

<div v-click class="text-lg font-semibold">
What did <em>you</em> have to invent?
</div>

</div>

::right::

<div class="mt-10">
<img src="/confwatch.png" class="rounded shadow-lg border border-[#e3e6ea]" alt="Conferences we follow" />
<div class="mt-2 text-xs opacity-55 text-center">
<a href="https://confs.rauljimenez.info/" target="_blank" rel="noopener">confs.rauljimenez.info</a> — mine, built for one company, every field tagged by hand
</div>
<div class="mt-4 text-xs text-center">
<a href="https://opentechevents.org/extensions/" target="_blank" rel="noopener">opentechevents.org/extensions</a>
</div>
</div>

<!--
~75 SECONDS, and it sets up the ask on the next slide. 3 clicks.

This is the worked example of "try to break it", not a tool demo. Do not
walk the UI.

"I needed to compare 86 conferences. Some of what I needed OTE already has.
The rest I invented in my own corner — a tag family with prefixes — where
it is useful to exactly one person: me."

CLICK 1 — the sponsor prospectus. This one lands for a DevRel room: every
sponsorship conversation today starts with an email asking for a PDF. A
link and a few numbers in the feed would remove a whole round trip.

CLICK 2 — how extensions work, and this is the part people do not expect:
extra fields are allowed on purpose, and they graduate into the core when
the real feeds show adoption. So nobody has to win an argument first — you
publish the field, and the data decides.

CLICK 3 — the question. Ask it, then STOP TALKING. If anyone answers out
loud, that is worth more than the rest of your slot.

RECORDED TALK — say this here:
"I'm not proposing a spec so my employer can plan its calendar. DevRel is
just the version of this problem someone pays me to care about."
-->

---
layout: default
---

# What I actually want from this room

<div class="mt-6 ote-card p-5 !border-2 !border-[#2b5bd7]">
<div class="text-xs uppercase tracking-wide ote-accent mb-2">The main one</div>
<div class="text-2xl font-semibold">Does this belong at the DevRel Foundation?</div>
<div class="mt-3 opacity-75">In Spain, we're finding early adopters one conversation at a time. This network could bring together organizers, platforms, and directories from more regions to test what a shared event format needs across languages and event types.</div>
</div>

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="ote-card p-4">
<div class="font-semibold mb-1">Tell us what's missing</div>
<div class="opacity-70">Something OTE can't describe, one field you'd need. Extra fields are allowed on purpose and <strong>graduate into the core</strong> when real feeds use them.</div>
<div class="text-xs mt-1"><a href="https://opentechevents.org/extensions/" target="_blank" rel="noopener">opentechevents.org/extensions</a></div>
</div>

<div class="ote-card p-4">
<div class="font-semibold mb-1">Bring the idea to your network</div>
<div class="opacity-70">Explain what a shared event format could make possible. Feel free to reuse or adapt these slides, or introduce us to someone who could try the format.</div>
<div class="text-xs mt-1"><a href="https://github.com/hhkaos/ote-spec-devrel-foundation" target="_blank" rel="noopener">Find this slide source on GitHub</a></div>
</div>

</div>

<div class="mt-7 flex gap-8 text-sm opacity-80">
<div><strong><a href="https://opentechevents.org/why/" target="_blank" rel="noopener">opentechevents.org</a></strong> · the spec and the why</div>
<div><strong><a href="https://github.com/OpenTechEvents/opentechevents-spec/discussions" target="_blank" rel="noopener">github.com/OpenTechEvents</a></strong> · issues &amp; discussions</div>
</div>

<!--
~90 SECONDS, then stop talking.

In Spain, we've been reaching organizers and directories one at a time.
That could already help us solve local problems. I think there's a bigger
opportunity if the same format can work for people in different countries.

A local meetup, a multilingual conference, and a directory that covers
several countries can each show us different gaps. **Could the Foundation
bring those groups together to test the format with real events?** As more
communities depend on it, neutral stewardship would help them trust and
shape it together. Ask whether the Foundation would be the right home to
help drive and steward a project like this.

Then the two smaller asks.

TELL US WHAT'S MISSING — frame it as openness, not as a confession. Extra
fields are allowed by design and graduate into the core when the real feeds
show people using them. Nobody has to win an argument to get a field in;
they publish it, and the data decides. That is the most useful thing anyone
can send while this is still 0.x.

BRING THE IDEA TO YOUR COMMUNITY

"I think broad adoption could take years. A project like this would need
major events, companies, directories, and people with reach in their
communities to try a shared format, share what they learn, and help others
adopt it.

If the problem sounds familiar, bring it to your team or community. Use
examples from your own work and feel free to adapt these slides. If you know
someone who could try publishing or reading a feed, an introduction would
help too."

CLOSE ON THE ROOM, NOT THE SPEC:
"Even if OTE turns out to be the wrong answer, the question stands: your
events and the communities that would amplify them still have no shared
format. If someone has a better answer, I would genuinely rather adopt it."

AFTER THE CALL: post this deck plus the open questions in the Touchpoints
GitHub Discussions thread. The async discussion is worth more than the 12
minutes.
-->

---
layout: default
class: px-16
---

<div class="grid grid-cols-[1.15fr_auto] gap-12 items-center h-full">

<div>

# Thank you

<div class="mt-5 space-y-3 text-base">
<div>Tell me what OTE <strong>can't</strong> describe yet.</div>
<div>Bring the idea to your team or community.</div>
<div>And tell me whether this belongs at the Foundation.</div>
</div>

<div class="mt-7 text-sm space-y-1">
<div><a href="https://opentechevents.org/why/" target="_blank" rel="noopener">opentechevents.org/why</a> · the problem, in long form</div>
<div><a href="https://github.com/OpenTechEvents/opentechevents-spec/discussions" target="_blank" rel="noopener">github.com/OpenTechEvents</a> · issues &amp; discussions</div>
</div>

<div class="mt-8 text-xs ote-faint">OpenTechEvents Specification · Draft 0.6 · still breakable · that's the point</div>

</div>

<div class="text-center">
<img src="/avatar.png" class="avatar" alt="Raúl Jiménez Ortega" />
<div class="mt-3 font-semibold text-base">Raúl Jiménez Ortega</div>
<div class="text-xs ote-faint">Developer Relations Lead, Esri · Community Builders</div>

<img src="/qr-links.png" class="qr mt-5" alt="QR code to links.rauljimenez.info" />
<div class="mt-2 text-sm"><a href="https://links.rauljimenez.info/" target="_blank" rel="noopener">links.rauljimenez.info</a></div>
<div class="text-xs ote-faint mt-1">LinkedIn · Bluesky · Mastodon · GitHub</div>
<div class="text-xs ote-faint">— wherever you already are</div>
</div>

</div>

<style>
.avatar { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; margin: 0 auto; border: 3px solid var(--ote-accent); }
.qr { width: 148px; height: 148px; margin: 1.1rem auto 0; border: 1px solid var(--ote-line); border-radius: 8px; padding: 7px; background: #fff; }
</style>

<!--
Leave this up for the whole Q&A — the QR needs time on screen, and the
three asks are the only thing worth having visible while people talk.

Do not read the asks again. You just made them. Say something like:
"That's it — the links are there, and I'm easy to find. I'd rather spend
the rest of the time on your questions than on my slides."

Backup slides follow. Don't present them.
-->

---
layout: default
class: px-14
---

# Backup · “why not just…”

<div class="grid grid-cols-2 gap-x-7 gap-y-5 mt-5 text-xs">

<div>
<div class="font-semibold text-sm mb-1">…schema.org?</div>
<div class="opacity-70">Vocabulary without the operational conventions. <code>DataFeed</code> and <code>ItemList</code> can describe a list, but nothing settles discovery, freshness, coverage or validation — so nobody ships one. OTE maps to schema.org closely and exports it.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">…iCalendar?</div>
<div class="opacity-70">Subscription without vocabulary. No CFP, no pricing, no tags, no eligibility, no feed metadata. OTE exports <code>.ics</code> too — and borrows its date model.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">…ActivityPub / Mobilizon?</div>
<div class="opacity-70">Those ask you to join a network. An OTE feed can live on your domain or a platform's, with the organizer deciding what to publish. A hosted feed needs no infrastructure of your own, and others can share it through those networks.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">Doesn’t schema.org have CFPs now?</div>
<div class="opacity-70">Partly. <code>hasParticipationOffer</code> (Event → Offer) covers calls for proposals, but it sits in schema.org’s <strong>pending</strong> area, not core, and carries no travel or accommodation detail. If it graduates, OTE should align.</div>
</div>

</div>

<!--
Q&A ammunition. Never presented — you stop at "Thank you". Costs no time.
-->

---
layout: default
class: px-14
---

# Backup · the awkward ones

<div class="grid grid-cols-2 gap-x-7 gap-y-5 mt-5 text-xs">

<div>
<div class="font-semibold text-sm mb-1">Who decides what goes in the spec?</div>
<div class="opacity-70">Open question, and part of why governance matters. Today it’s GitHub issues and discussions, 0.x, nothing locked. Extra fields are allowed and graduate into the core once real feeds use them.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">What stops spam?</div>
<div class="opacity-70">Nothing in the format — by design. Curation stays with each consumer, exactly as it does today. A format only makes ingestion cheap; it doesn’t decide what deserves listing.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">Why should I trust this will last?</div>
<div class="opacity-70">You shouldn’t, yet. It’s a static file under an open licence that you can publish on your own domain or a platform's. You decide what goes into it, and you still have a well-structured JSON file.</div>
</div>

<div>
<div class="font-semibold text-sm mb-1">Why translations instead of one feed per language?</div>
<div class="opacity-70">JSON-LD can tag values by language, so this isn’t expressiveness — it’s <strong>identity</strong>. Parallel feeds mean the same <code>id</code> twice (aggregators pick a winner) or two <code>id</code>s (two events downstream for one), and they drift apart. One event, one id — nothing to deduplicate.</div>
</div>

</div>

<!--
Also know that prior art is documented at opentechevents.org/prior-art, in
case someone asks whether anyone has tried this before. They have.
-->
