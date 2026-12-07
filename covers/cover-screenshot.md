<!-- Alternative cover: full-bleed screenshot of opentechevents.org behind a dark scrim.
     To use it, replace everything in slides.md from the top down to (not including)
     the 'Where I'm coming from' slide with the block below.
     Known issues: the site screenshot is in Spanish, and the ghosted page text
     collides with the headline. -->

---
theme: default
title: 'OpenTechEvents Specification'
info: |
  OpenTechEvents Specification — DevRel Foundation Community Touchpoints.
  We can't be strategic about events we can't compare.
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: fade
mdc: true
layout: cover
background: /ote-site.png
class: ote-cover
fonts:
  sans: Inter
  mono: JetBrains Mono
---

<div class="ote-cover-inner">

<div class="flex items-center gap-3 mb-7">
  <span class="ote-badge" style="width:46px;height:46px;font-size:15px">OTE</span>
  <span class="ote-draft">Draft 0.x</span>
</div>

<h1 class="ote-wordmark">
  <span class="hl">O</span>pen<span class="hl">T</span>ech<span class="hl">E</span>vents
  <span class="ote-spec-word">Specification</span>
</h1>

<p class="ote-tagline">We can't be strategic about events we can't compare.</p>

<p class="ote-byline">
  Raúl Jiménez · Developer Relations Lead, Esri · Community Builders<br>
  DevRel Foundation · Community Touchpoints
</p>

</div>

<style>
.ote-cover::before { filter: saturate(.25); }
.ote-cover::after {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(100deg, rgba(16,19,26,.96) 0%, rgba(16,19,26,.93) 48%, rgba(16,19,26,.72) 100%);
}
.ote-cover-inner { position: relative; z-index: 1; }
.ote-wordmark {
  font-size: 4.1rem; line-height: 1.02; font-weight: 800;
  letter-spacing: -0.035em; color: #fff !important; margin: 0;
}
.ote-wordmark .hl { color: #8fb0fb; }
.ote-spec-word { display: block; font-weight: 300; color: #c3c9d6; }
.ote-tagline {
  margin-top: 1.6rem; font-size: 1.6rem; font-weight: 500;
  color: #eaf0fe; max-width: 24ch; line-height: 1.25;
}
.ote-byline { margin-top: 2.6rem; font-size: .8rem; color: #9aa3b4; line-height: 1.6; }
</style>

<!--
TIMING TARGET: 12 minutes of content. Slides marked [CUT] can be dropped live if short on time.

Opening line, do not read the slide:
"We are all asked to be strategic about events. The hard part was never
finding them — it's that there is no way to compare them without opening a
few hundred websites. I want to talk about why, and about a draft spec that
might help. It's at 0.6, still breakable, and this is exactly the room that
should break it."

Note the title is a PROBLEM, not a promise. Slide 5 is where you pay it off.
-->
