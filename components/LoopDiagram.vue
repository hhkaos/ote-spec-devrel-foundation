<template>
<svg viewBox="0 0 1180 560" class="loop" role="img" aria-label="The organizer controls what goes into one feed, hosted on their own or a platform's domain. Consumers can use three generated formats or read the feed directly.">
<defs>
<marker id="ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0 0 10 5 0 10z" fill="currentColor" />
</marker>
</defs>

<!-- publisher -->
<g>
<rect x="20" y="180" width="200" height="110" rx="10" class="box pub" />
<text x="120" y="224" class="h">Organizer</text>
<text x="120" y="254" class="s">a meetup, a conference</text>
</g>

<!-- the feed -->
<g>
<path class="edge" d="M226 235H330" marker-end="url(#ar)" />
<rect x="340" y="175" width="190" height="120" rx="10" class="box feed" />
<text x="435" y="199" class="h">events.json</text>
<text x="435" y="223" class="s mono">OTE feed</text>
<text x="435" y="247" class="s">Organizer controls</text>
<text x="435" y="265" class="s">what gets published</text>
<text x="435" y="283" class="dim">Own or platform domain</text>
<text x="370" y="332" class="s dim">written once</text>
</g>

<!-- 1 · the three exports, generated -->
<g v-click="1">
<path class="edge" d="M536 205Q580 140 640 118" marker-end="url(#ar)" />
<path class="edge" d="M536 235H640" marker-end="url(#ar)" />
<path class="edge" d="M536 265Q580 330 640 352" marker-end="url(#ar)" />
<rect x="650" y="90" width="170" height="56" rx="8" class="box out" />
<text x="735" y="124" class="s2">iCalendar (.ics)</text>
<rect x="650" y="208" width="170" height="56" rx="8" class="box out" />
<text x="735" y="242" class="s2">RSS / JSON Feed</text>
<rect x="650" y="326" width="170" height="56" rx="8" class="box out" />
<text x="735" y="360" class="s2">schema.org/Event</text>
<text x="735" y="60" class="s accent">she never chose between standards — she got all three</text>
</g>

<!-- 2 · who is on the other end -->
<g v-click="2">
<path class="edge" d="M826 118Q890 140 930 170" marker-end="url(#ar)" />
<path class="edge" d="M826 236H930" marker-end="url(#ar)" />
<path class="edge" d="M826 354Q890 330 930 302" marker-end="url(#ar)" />
<rect x="940" y="140" width="220" height="190" rx="10" class="box cons" />
<text x="1050" y="176" class="h">Consumers</text>
<text x="1050" y="206" class="s">attendees · speakers</text>
<text x="1050" y="232" class="s">sponsors · directories</text>
<text x="1050" y="258" class="s">bots · newsletters</text>
<text x="1050" y="284" class="s">search · your own site</text>
<text x="1050" y="312" class="s accent2">in the tools they already use</text>
</g>

<!-- 3 · or skip the exports entirely -->
<g v-click="3">
<path class="direct" d="M470 303Q470 470 740 476T1046 338" marker-end="url(#ar)" />
<text x="740" y="516" class="s direct-label">…or read the OTE feed directly with a compatible tool.</text>
</g>
</svg>
</template>

<style scoped>
.loop { display: block; width: 100%; height: auto; color: #6f7787; }
.loop text { text-anchor: middle; fill: currentColor; font-family: inherit; }
.box { fill: none; stroke: currentColor; stroke-width: 1.6; }
.pub { stroke: #2b5bd7; }
.feed { stroke: #0f8a5f; stroke-width: 2.4; }
.out { stroke: #64748b; }
.cons { stroke: #b06d00; }
.edge { fill: none; stroke: currentColor; stroke-width: 1.6; }
.direct { fill: none; stroke: #0f8a5f; stroke-width: 2.4; stroke-dasharray: 7 6; color: #0f8a5f; }
.h { font-size: 21px; font-weight: 650; fill: #10131a; }
.s { font-size: 15px; }
.s2 { font-size: 15px; fill: #4a5265; }
.mono { font-family: ui-monospace, monospace; }
.dim { opacity: .65; font-size: 13px; }
.accent { fill: #4a5265; font-size: 14px; font-style: italic; }
.accent2 { fill: #b06d00; font-size: 13.5px; font-style: italic; }
.direct-label { fill: #0f8a5f; font-size: 15px; font-weight: 600; }

.edge, .direct { stroke-dasharray: 700; stroke-dashoffset: 0; transition: stroke-dashoffset .85s ease .1s; }
.direct { stroke-dasharray: 7 6; }
g.slidev-vclick-hidden .edge { stroke-dashoffset: 700; transition: none; }
.box, .h, .s, .s2, .accent, .accent2 { transition: opacity .35s ease; }
@media (prefers-reduced-motion: reduce) { .edge, .direct, .box { transition: none; } }
</style>
