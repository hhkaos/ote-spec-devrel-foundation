<script setup>
import { useSlideContext } from '@slidev/client'
const { $clicks } = useSlideContext()
</script>

<template>
<pre class="ex"><span class="p">{</span>
  <span class="k">"name"</span><span class="p">:</span> <span class="v">"PyAlmería — Intro to async/await"</span><span class="p">,</span>
  <span class="k">"startDate"</span><span class="p">:</span> <span class="v">"2027-03-18T18:30"</span><span class="p">,</span>
  <span class="k">"timezone"</span><span class="p">:</span> <span class="v">"Europe/Madrid"</span><span class="p">,</span>
  <span class="k">"attendanceMode"</span><span class="p">:</span> <span class="v">"hybrid"</span><span class="p">,</span>
  <span class="k">"organizers"</span><span class="p">:</span> <span class="p">[{</span> <span class="k">"name"</span><span class="p">:</span> <span class="v">"PyAlmería"</span> <span class="p">}],</span>
  <span class="k">"tags"</span><span class="p">:</span> <span class="p">[</span><span class="v">"python"</span><span class="p">,</span> <span class="v">"async"</span><span class="p">],</span>
  <span class="k">"languages"</span><span class="p">:</span> <span class="p">[</span><span class="v">"es"</span><span class="p">],</span>
  <span class="k">"status"</span><span class="p">:</span> <span class="v">"scheduled"</span><template v-if="$clicks >= 3"><span class="p">,</span>
<span class="add">  <span class="ak">"eligibility"</span><span class="ap">:</span> <span class="ap">{</span> <span class="ak">"type"</span><span class="ap">:</span> <span class="av">"open"</span> <span class="ap">},</span></span>
<span class="add">  <span class="ak">"cfp"</span><span class="ap">:</span> <span class="ap">{</span> <span class="ak">"closesAt"</span><span class="ap">:</span> <span class="av">"2027-02-12"</span><span class="ap">,</span></span>
<span class="add">           <span class="ak">"coversTravel"</span><span class="ap">:</span> <span class="av">true</span> <span class="ap">},</span></span>
<span class="add">  <span class="ak">"license"</span><span class="ap">:</span> <span class="av">"CC-BY-4.0"</span><span class="ap">,</span></span>
<span class="add">  <span class="ak">"translations"</span><span class="ap">:</span> <span class="ap">{</span> <span class="ak">"en"</span><span class="ap">:</span> <span class="ap">{</span> <span class="ak">"name"</span><span class="ap">:</span> <span class="av">"…"</span> <span class="ap">} }</span></span></template>
<span class="p">}</span></pre>
</template>

<style scoped>
.ex {
  margin: 0;
  background: var(--ote-bg-dark);
  border-radius: var(--ote-radius);
  padding: .8em .95em;
  font-family: var(--slidev-code-font-family, ui-monospace, monospace);
  font-size: .6rem;
  line-height: 1.75;
  color: #c9d1e1;
  white-space: pre;
  overflow: hidden;
}
.k { color: #8fb0fb; }
.v { color: #6fd3a3; }
.p { color: #6f7787; }

/* the fields core schema.org has no answer for */
.add { display: inline; }
.ak { color: #ffcf7a; }
.av { color: #ffd9a0; }
.ap { color: #b08a4e; }
.add { animation: addIn .4s ease both; }
@keyframes addIn { from { opacity: 0; } to { opacity: 1; } }
@media (prefers-reduced-motion: reduce) { .add { animation: none; } }
</style>
