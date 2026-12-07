<script setup>
const rnd = (s) => { const x = Math.sin(s * 127.1 + 311.7) * 43758.5453; return x - Math.floor(x) }

// Directories overlap on purpose: the best-known events sit in the overlaps.
const CLUSTERS = [
  { id: 'a', cx: 356, cy: 206, rx: 214, ry: 112, labelY: 80,
    name: 'EuroTech Calendar', rule: 'conferences only · 500+ attendees',
    accepts: n => n.kind === 'conf' && n.big },
  { id: 'b', cx: 624, cy: 352, rx: 224, ry: 118, labelY: 452,
    name: 'Priya’s directory', rule: 'one country · nothing corporate',
    accepts: n => n.local && !n.corporate },
  { id: 'c', cx: 884, cy: 206, rx: 208, ry: 110, labelY: 80,
    name: 'DevEvents.io', rule: 'free and community-run only',
    accepts: n => n.free },
]
const byId = Object.fromEntries(CLUSTERS.map(c => [c.id, c]))

const inside = (n, c) =>
  ((n.x - c.cx) ** 2) / (c.rx ** 2) + ((n.y - c.cy) ** 2) / (c.ry ** 2) < 0.84

const nodes = []
for (let i = 0; i < 76; i++) {
  const n = {
    i,
    x: 60 + rnd(i + 1) * 1158,
    y: 76 + rnd(i + 51) * 396,
    kind: rnd(i + 101) > 0.66 ? 'conf' : 'meetup',
    big: rnd(i + 151) > 0.42,
    local: rnd(i + 201) > 0.46,
    corporate: rnd(i + 251) > 0.8,
    free: rnd(i + 301) > 0.38,
    drift: i % 4,
  }
  n.r = n.kind === 'conf' ? 6.2 : 4.4
  n.dirs = CLUSTERS.filter(c => inside(n, c) && c.accepts(n)).map(c => c.id)
  nodes.push(n)
}
// The handful everyone already knows: sitting in the overlaps, listed twice.
const FAMOUS = [
  { x: 486, y: 272, dirs: ['a', 'b'], kind: 'conf', big: true },
  { x: 758, y: 266, dirs: ['b', 'c'], kind: 'conf', big: true },
  { x: 806, y: 292, dirs: ['b', 'c'], kind: 'meetup', big: false },
]
FAMOUS.forEach((f, k) => nodes.push({
  ...f, i: 900 + k, r: f.kind === 'conf' ? 6.2 : 4.4,
  local: true, corporate: false, free: true, drift: k % 4,
}))

const multi = nodes.filter(n => n.dirs.length > 1)
const listed = nodes.filter(n => n.dirs.length > 0)

// Two named events, placed where no directory reaches them.
const ana   = { x: 232, y: 436, r: 5.6, kind: 'meetup', label: 'Ana · a Rust meetup' }
const marco = { x: 1118, y: 408, r: 7.2, kind: 'conf', label: 'Marco · frontend, covers travel' }

// Ana runs a free, local, community meetup — so two of the three directories
// would take her. EuroTech is conferences only: she cannot even apply.
const ANA_ELIGIBLE = ['b', 'c']
// Eight places, drawn as a fan rather than eight labelled boxes: the count
// is the point, the names belong in one line of prose underneath.
const spokes = Array.from({ length: 8 }, (_, k) => {
  const ang = -Math.PI + (k * Math.PI) / 7
  return {
    x1: ana.x + Math.cos(ang) * 13, y1: ana.y + Math.sin(ang) * 13,
    x2: ana.x + Math.cos(ang) * 38, y2: ana.y + Math.sin(ang) * 38,
    dx: ana.x + Math.cos(ang) * 44, dy: ana.y + Math.sin(ang) * 44,
  }
})

const SEEKERS = [
  { id: 'L', name: 'Lucia', role: 'attendee', x: 150,
    query: '“Rust events I could actually get to”',
    dirs: ['b'], strayPick: n => n.kind === 'meetup' && n.x < 760, strayN: 2,
    miss: ana, missText: 'Ana’s Rust meetup — exactly her query, and in none of it' },
  { id: 'O', name: 'Omar', role: 'speaker', x: 150,
    query: '“frontend CFPs that cover travel”',
    dirs: ['a', 'c'], strayPick: n => n.kind === 'conf', strayN: 2,
    miss: marco, missText: 'Marco’s conference covers travel. Omar never saw it' },
  { id: 'H', name: 'Hana', role: 'sponsor', x: 150,
    query: '“communities where the people we hire actually are”',
    dirs: ['c'], strayPick: n => n.kind === 'meetup' && n.x > 600, strayN: 3,
    miss: null, missText: 'the meetups she wants are too small for any directory to carry' },
]
for (const s of SEEKERS) {
  const inDirs = nodes.filter(n => n.dirs.some(d => s.dirs.includes(d)))
  // the handful anyone turns up by word of mouth, outside every directory
  const stray = nodes.filter(n => n.dirs.length === 0 && s.strayPick(n)).slice(0, s.strayN)
  s.sees = [...new Set([...inDirs, ...stray])]
  s.strayNodes = stray
}
</script>

<template>
<svg viewBox="0 0 1280 600" class="field" role="img" aria-label="A field of tech events; directories cover overlapping parts of it and each person searching sees only a fraction">
<defs>
<filter id="soft" x="-60%" y="-60%" width="220%" height="220%">
<feGaussianBlur stdDeviation="3.5" result="b" />
<feMerge><feMergeNode in="b" /><feMergeNode in="SourceGraphic" /></feMerge>
</filter>
</defs>

<!-- legend -->
<circle cx="56" cy="22" r="4.4" class="n meetup" />
<text x="68" y="27" class="legend">meetup</text>
<circle cx="146" cy="22" r="6.2" class="n conf" />
<text x="158" y="27" class="legend">conference</text>
<circle cx="258" cy="22" r="6.2" class="n conf" />
<circle cx="258" cy="22" r="10.5" class="multiring" />
<text x="274" y="27" class="legend">listed in more than one</text>

<!-- base · the whole field -->
<g>
<circle v-for="n in nodes" :key="n.i" :cx="n.x" :cy="n.y" :r="n.r"
        :class="['n', n.kind === 'conf' ? 'conf' : 'meetup', 'd' + n.drift]"
        :style="{ animationDelay: (n.i * 0.013) + 's' }" />
</g>

<!-- 1 · the directories -->
<g v-click="1">
<ellipse v-for="c in CLUSTERS" :key="c.id" :cx="c.cx" :cy="c.cy" :rx="c.rx" :ry="c.ry"
         :class="['blob', 'blob-' + c.id]" />

<rect x="0" y="62" width="1280" height="420" class="veil soft-veil" />
<circle v-for="n in listed" :key="'li' + n.i" :cx="n.x" :cy="n.y" :r="n.r"
        :class="['n', n.kind === 'conf' ? 'conf' : 'meetup']" />

<g v-for="c in CLUSTERS" :key="'l' + c.id">
<text :x="c.cx" :y="c.labelY" class="cname">{{ c.name }}</text>
<text :x="c.cx" :y="c.labelY + 19" class="crule">{{ c.rule }}</text>
</g>
<text x="56" y="48" class="hint">shaded areas = directories and aggregators · a dot inside one is only listed if it matches the rule</text>

<!-- the famous few, in several at once -->
<circle v-for="n in multi" :key="'m' + n.i" :cx="n.x" :cy="n.y" :r="n.r + 4.5" class="multiring" />
</g>

<!-- 2 · what it costs Ana to be in the picture -->
<g v-click="[2, 3]">
<rect x="0" y="62" width="1280" height="420" class="veil" />
<g v-for="(sp, k) in spokes" :key="k">
<line :x1="sp.x1" :y1="sp.y1" :x2="sp.x2" :y2="sp.y2" class="spoke" />
<circle :cx="sp.dx" :cy="sp.dy" r="3.2" class="spokedot" />
</g>

<ellipse v-for="id in ANA_ELIGIBLE" :key="'e' + id" :cx="byId[id].cx" :cy="byId[id].cy"
         :rx="byId[id].rx" :ry="byId[id].ry" :class="['blob', 'blob-' + id]" />
<path v-for="id in ANA_ELIGIBLE" :key="'k' + id" class="ask"
      :d="`M${ana.x} ${ana.y}Q${(ana.x + byId[id].cx) / 2} ${ana.y - 40} ${byId[id].cx} ${byId[id].cy + byId[id].ry}`" />

<ellipse :cx="byId.a.cx" :cy="byId.a.cy" :rx="byId.a.rx" :ry="byId.a.ry" class="blob blob-off" />
<text :x="byId.a.cx" :y="byId.a.cy" class="noteligible">✕ conferences only — she can’t even apply here</text>

<circle :cx="ana.x" :cy="ana.y" :r="ana.r + 1" class="n meetup" />
<text :x="ana.x" :y="ana.y + 62" class="missname mid">{{ ana.label }}</text>
<text :x="ana.x" :y="ana.y + 80" class="miss mid">one night · <tspan class="count">eight</tspan> posts, by hand</text>
<text :x="ana.x" :y="ana.y + 97" class="chan mid">Meetup · LinkedIn · Mastodon · Telegram</text>
<text :x="ana.x" :y="ana.y + 112" class="chan mid">Instagram · X · newsletter · her own site</text>
</g>

<!-- 3,4,5 · one seeker at a time: what they can actually see -->
<template v-for="(s, si) in SEEKERS" :key="s.id">
<g v-click="[3 + si, 4 + si]">
<rect x="0" y="62" width="1280" height="420" class="veil" />

<ellipse v-for="id in s.dirs" :key="'sb' + id" :cx="byId[id].cx" :cy="byId[id].cy"
         :rx="byId[id].rx" :ry="byId[id].ry" :class="['blob', 'blob-' + id]" />
<g v-for="id in s.dirs" :key="'sl' + id">
<text :x="byId[id].cx" :y="byId[id].labelY" class="cname">{{ byId[id].name }}</text>
<text :x="byId[id].cx" :y="byId[id].labelY + 19" class="crule">{{ byId[id].rule }}</text>
</g>

<circle v-for="n in s.sees" :key="'sn' + n.i" :cx="n.x" :cy="n.y" :r="n.r"
        :class="['n', n.kind === 'conf' ? 'conf' : 'meetup']" />

<path v-for="id in s.dirs" :key="'bm' + id" class="beam"
      :d="`M${s.x + 28} 528Q${(s.x + byId[id].cx) / 2} ${byId[id].cy + 160} ${byId[id].cx} ${byId[id].cy + byId[id].ry - 6}`" />
<path v-for="n in s.strayNodes" :key="'bs' + n.i" class="beam stray"
      :d="`M${s.x + 28} 528Q${(s.x + n.x) / 2} ${n.y + 140} ${n.x} ${n.y + 10}`" />

<circle :cx="s.x" cy="542" r="18" class="seeker" />
<text :x="s.x" y="548" class="sid">{{ s.id }}</text>
<text :x="s.x + 30" y="536" class="sname">{{ s.name }} · {{ s.role }}</text>
<text :x="s.x + 30" y="556" class="swant">{{ s.query }}</text>

<g v-if="s.miss">
<circle :cx="s.miss.x" :cy="s.miss.y" :r="s.miss.r" :class="['n', s.miss.kind === 'conf' ? 'conf' : 'meetup']" />
<circle :cx="s.miss.x" :cy="s.miss.y" r="16" class="ring" />
<text :x="s.miss.x" :y="s.miss.y - 26" class="missname mid">{{ s.miss.label }}</text>
</g>
<text x="640" y="512" class="missline">{{ s.missText }}</text>
</g>
</template>

<!-- the line -->
<g v-click="6">
<text x="640" y="584" class="punch">Nobody did anything wrong. They still never met.</text>
</g>
</svg>
</template>

<style scoped>
.field { display: block; width: 100%; height: auto; }
.field text { font-family: inherit; }
.cname, .crule, .missname, .miss, .sname, .swant, .chan, .hint, .missline, .noteligible {
  paint-order: stroke; stroke: #fff; stroke-width: 3.4px; stroke-linejoin: round;
}
.mid { text-anchor: middle; }

.legend { font-size: 13px; fill: var(--ote-ink-faint); }
.hint { font-size: 12.5px; fill: var(--ote-ink-faint); font-style: italic; }
.cname { font-size: 15px; font-weight: 700; text-anchor: middle; fill: var(--ote-ink); }
.crule { font-size: 12.5px; font-style: italic; text-anchor: middle; fill: var(--ote-warn); }
.chan { font-size: 11.5px; fill: var(--ote-ink-faint); }
.noteligible { font-size: 13px; text-anchor: middle; fill: var(--ote-ink-faint); font-style: italic; }
.sid { font-size: 13px; font-weight: 800; text-anchor: middle; fill: var(--ote-ok); }
.sname { font-size: 15.5px; font-weight: 700; fill: var(--ote-ink); }
.swant { font-size: 13px; fill: var(--ote-ink-soft); font-style: italic; }
.missname { font-size: 14px; font-weight: 700; fill: #9d391c; }
.miss { font-size: 12.5px; fill: var(--ote-ink-soft); text-anchor: middle; }
.missline { font-size: 14px; text-anchor: middle; fill: #9d391c; font-weight: 600; }
.punch { font-size: 21px; font-weight: 700; text-anchor: middle; fill: var(--ote-ink); }

.n { stroke: none; }
.meetup { fill: var(--ote-accent); }
.conf { fill: var(--ote-warn); }
.multiring { fill: none; stroke: var(--ote-accent-ink); stroke-width: 1.6; }

.blob { stroke-width: 1.6; fill-opacity: .07; }
.blob-a { fill: var(--ote-accent); stroke: var(--ote-accent); }
.blob-b { fill: var(--ote-ok); stroke: var(--ote-ok); }
.blob-c { fill: var(--ote-warn); stroke: var(--ote-warn); }
.blob-off { fill: none; stroke: var(--ote-ink-faint); stroke-dasharray: 6 6; opacity: .5; }

.veil { fill: #fff; opacity: .72; }
.soft-veil { opacity: .52; }
.spokedot { fill: var(--ote-accent); opacity: .8; }
.count { font-weight: 800; fill: #9d391c; }
.spoke { stroke: var(--ote-ink-faint); stroke-width: 1; opacity: .55; }
.ask { fill: none; stroke: var(--ote-warn); stroke-width: 1.4; stroke-dasharray: 5 5; }
.beam { fill: none; stroke: var(--ote-ok); stroke-width: 1.6; opacity: .8; }
.beam.stray { stroke-dasharray: 4 5; opacity: .55; }
.seeker { fill: #fff; stroke: var(--ote-ok); stroke-width: 2; filter: url(#soft); }
.ring { fill: none; stroke: #9d391c; stroke-width: 2.4; }

/* ——— motion ——————————————————————————————————————————— */
@keyframes nodeIn { from { opacity: 0; transform: scale(.1); } to { opacity: .92; transform: scale(1); } }

.n { transform-box: fill-box; transform-origin: center; }
.d0, .d1, .d2, .d3 { opacity: 0; animation: nodeIn .45s ease forwards; }

.blob, .multiring { transition: transform .5s cubic-bezier(.22,.9,.3,1), opacity .4s ease; transform-box: fill-box; transform-origin: center; }
g.slidev-vclick-hidden .blob, g.slidev-vclick-hidden .multiring { transform: scale(.55); }

.spoke, .ask, .beam { stroke-dasharray: 520; stroke-dashoffset: 0; transition: stroke-dashoffset .8s ease; }
.beam.stray, .ask { stroke-dasharray: 5 5; }
g.slidev-vclick-hidden .spoke { stroke-dashoffset: 520; transition: none; }

@keyframes ringIn { from { opacity: 0; stroke-width: 7; } to { opacity: 1; stroke-width: 2.4; } }
@keyframes ringPulse { 0%, 100% { opacity: 1; } 50% { opacity: .22; } }
.ring { animation: ringIn .45s ease both, ringPulse 1.15s ease .45s 3; }
g.slidev-vclick-hidden .ring { animation: none; }

@media (prefers-reduced-motion: reduce) {
  .d0, .d1, .d2, .d3 { animation: none; opacity: .92; }
  .ring { animation: none; }
  .blob, .multiring, .spoke, .ask, .beam { transition: none; }
}
</style>
