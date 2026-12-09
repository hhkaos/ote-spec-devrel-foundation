<template>
  <svg viewBox="0 0 1280 830" class="croquis" role="img" aria-labelledby="croquis-h croquis-d">
    <title id="croquis-h">How we find out about tech events</title>
    <desc id="croquis-d">Qualitative sketch in four steps: in-person growth, COVID and formats, the standards and the places events actually live, and the question that follows.</desc>
    <defs>
      <pattern id="grid" width="24" height="24" patternUnits="userSpaceOnUse">
        <path d="M24 0H0V24" fill="none" stroke="#718ba0" stroke-opacity=".14" />
      </pattern>
    </defs>
    <rect width="1280" height="830" fill="url(#grid)" />
    <path d="M30 0L32 830" stroke="#cb7159" opacity=".48" />

    <text x="54" y="58" class="title">How we find out about tech events</text>
    <path class="ink blue" opacity=".55" d="M56 71Q289 65 530 70T1010 67" />
    <text x="57" y="99" class="small muted">From the early 2000s to today · qualitative sketch</text>

    <!-- timeline -->
    <path class="ink" d="M62 352Q450 350 841 353L1215 350l-12-7m12 7-12 8" />
    <path class="ink" d="M76 346l1 14m333-14 1 14m414-14 1 14m369-14 1 14" />
    <text x="65" y="382" class="label">2000</text>
    <text x="389" y="382" class="label">2010</text>
    <text x="803" y="382" class="label">2020</text>
    <text x="1160" y="382" class="label">Today</text>

    <!-- step 1: growth -->
    <path class="ink blue thick" d="M79 326Q158 320 210 303T327 268Q381 251 426 245T549 203Q603 184 650 174T795 137" />
    <text x="103" y="278" class="label">Local groups and conferences</text>
    <text x="430" y="152" class="label">More meetups, more conferences</text>

    <!-- step 2: covid and formats -->
    <g v-click="1">
      <path d="M802 114L875 112 880 350 800 350Z" fill="#edb36d" opacity=".22" />
      <path class="ink blue thick" d="M795 137Q815 170 826 260T863 316Q904 314 934 268T1022 190Q1085 163 1154 154" />
      <path class="ink green" style="stroke-width:3.6" d="M430 332Q669 325 792 323Q811 321 824 269T863 215Q899 255 935 269T1138 277" />
      <path class="ink purple" stroke-dasharray="7 7" d="M650 342Q770 341 851 339Q906 338 948 327T1138 315" />
      <text x="820" y="137" class="label red">COVID</text>
      <text x="820" y="159" class="tiny red"><tspan x="820">Cancellations and</tspan><tspan x="820" dy="18">postponements</tspan></text>
      <text x="1148" y="142" class="small" style="fill:#285a94">In person</text>
      <text x="1148" y="283" class="small" style="fill:#237966">Online</text>
      <text x="1148" y="320" class="small" style="fill:#764b87">Hybrid</text>
    </g>

    <!-- step 3: the standards, then where it actually lives -->
    <text v-click="2" x="61" y="418" class="small bold">HOW THE INFORMATION TRAVELS —  standards already exist</text>
    <text v-click="3" x="61" y="447" class="small"><tspan class="bold">iCalendar</tspan> · dates you can subscribe to</text>
    <text v-click="4" x="470" y="447" class="small"><tspan class="bold">RSS</tspan> · updates as they happen</text>
    <text v-click="5" x="800" y="447" class="small"><tspan class="bold">Schema.org</tspan> · what search engines and scrapers read</text>
    <text v-click="6" x="61" y="472" class="tiny muted">Each solves a different piece.</text>

    <g v-click="7">
      <path class="ink" opacity=".4" d="M59 492Q390 489 622 493T1222 491" />
      <text x="61" y="522" class="small bold">WHERE IT ACTUALLY LIVES</text>
    </g>

    <g v-click="8">
      <rect x="60" y="536" width="370" height="146" rx="10" fill="none" stroke="#285a94" stroke-width="2" opacity=".55" />
      <text x="82" y="566" class="label" style="font-size:18px">Conference websites</text>
      <text x="82" y="594" class="small">One per event. A few publish</text>
      <text x="82" y="616" class="small">schema.org or RSS; most publish nothing</text>
      <text x="82" y="638" class="small">a machine can read easily.</text>
      <text x="82" y="665" class="tiny red">What you get: a mailing list and social accounts</text>
    </g>

    <g v-click="9">
      <rect x="455" y="536" width="370" height="146" rx="10" fill="none" stroke="#237966" stroke-width="2" opacity=".55" />
      <text x="477" y="566" class="label" style="font-size:18px">Directories</text>
      <text x="477" y="592" class="small">Event listings from multiple organizers.</text>
      <text x="477" y="615" class="tiny red">Each directory sets its own selection criteria.</text>
      <text x="477" y="635" class="tiny red">Legit, useful, but partial.</text>
      <text x="477" y="655" class="tiny red">Getting listed takes time.</text>
      <text x="477" y="675" class="tiny red">Most with no API or clear license.</text>
    </g>

    <g v-click="10">
      <rect x="850" y="536" width="370" height="146" rx="10" fill="none" stroke="#764b87" stroke-width="2" opacity=".55" />
      <text x="872" y="566" class="label" style="font-size:18px">Platforms</text>
      <text x="872" y="594" class="small">Event listings on Meetup, Eventbrite,</text>
      <text x="872" y="616" class="small">Sessionize, Luma, and many others.</text>
      <text x="872" y="643" class="tiny red">More platforms, more silos.</text>
      <text x="872" y="665" class="tiny red">No open API to read the events back out.</text>
    </g>

    <!-- step 4: the question -->
    <g v-click="11">
      <path d="M51 706Q412 701 598 706T1227 703L1230 812Q915 817 631 812T51 815Z" fill="#fff3d4" stroke="#9d391c" stroke-width="2.4" />
      <text x="72" y="752" class="label red">Who has time to find, evaluate and subscribe to all of this —</text>
      <text x="72" y="784" class="label red">for every conference they might care about?</text>
      <text x="760" y="752" class="small">The information is out there.</text>
      <text x="760" y="780" class="small bold">The experience is broken.</text>
    </g>

  </svg>
</template>

<style scoped>
.croquis { display: block; width: 100%; max-height: 100%; height: auto; background: #fffaf0; }
.croquis text { font-family: "Segoe Print", "Comic Sans MS", "Bradley Hand", cursive, sans-serif; fill: #233952; }
.title { font-weight: 750; font-size: 36px; }
.label { font-weight: 700; font-size: 20px; }
.small { font-size: 17px; }
.tiny { font-size: 14px; }
.bold { font-weight: 700; }
.ink { fill: none; stroke: #233952; stroke-width: 2.4; stroke-linecap: round; stroke-linejoin: round; }
.thick { stroke-width: 4; }
.blue { stroke: #285a94; }
.green { stroke: #237966; }
.purple { stroke: #764b87; }
.red { fill: #9d391c; }
.muted { fill: #5e6970; }
</style>
