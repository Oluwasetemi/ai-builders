---
theme: default
background: https://images.pexels.com/photos/8386440/pexels-photo-8386440.jpeg?auto=compress&cs=tinysrgb&w=1920
class: 'text-center'
highlighter: shiki
lineNumbers: true
info: |
  ## Building With AI
  A comprehensive module on AI-assisted development,
  best practices, and ethical considerations.
drawings:
  persist: false
css: unocss
title: Building With AI
titleTemplate: '%s - Oluwasetemi Ojo'
author: Oluwasetemi
download: false
browserExporter: true
exportFilename: build-with-ai-oluwasetemi
export:
  format: pdf
  timeout: 600000
  dark: false
  withClicks: false
  withToc: false
mermaid:
  theme: default
  timeout: 180000
transition: slide-left
mdc: true
hideInToc: true
overviewSnapshots: true
selectable: true
---

# Building With AI

## Mastering AI-Assisted Development

A comprehensive guide to working effectively with AI tools

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space to begin <carbon:arrow-right class="inline"/>
  </span>
</div>

---
hideInToc: true
---

# [Table Of Content]{.text-gradient}

<Toc minDepth="1" maxDepth="2"></Toc>


---
name: AI
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Fundamentals of </span>
  <span>AI</span>
  <sup v-click>how, tokens, probabilty, training</sup>
</div>
<div mt1 forward:delay-300 v-click>AI Build Blocks 🧱</div>
</h1>

---
src: ./pages/ai.md
---

---
name: Product
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Product </span>
  <span>Owner Mindset</span>
  <sup v-click>how, tokens, probabilty, training</sup>
</div>
<div mt1 forward:delay-300 v-click>Product Building Blocks 🧱</div>
</h1>

---
src: ./pages/product.md
---

---
name: Engineering
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>The Engineering </span>
  <span>Of The Product</span>
  <sup v-click>frontend, backend, devOps, qa</sup>
</div>
<div mt1 forward:delay-300 v-click>Technology Blocks 🧱</div>
</h1>

---
src: ./pages/engineering.md
---

---
name: Programming
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Intro to </span>
  <span>Programming</span>
  <sup v-click>codes, terminologies, concepts</sup>
</div>
<div mt1 forward:delay-300 v-click>Right Informamtion</div>
</h1>

---
src: ./pages/programming.md
---

---
name: Prompt
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Prompt </span>
  <span>Engineering</span>
  <sup v-click>spec, outcomes, boundaries, checklist</sup>
</div>
<div mt1 forward:delay-300 v-click>Goals, Constraints, Context, I/O, Acceptance, Non-goals</div>
</h1>

---
src: ./pages/prompt.md
---

---
name: Vibing
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Vibe </span>
  <span>Engineering</span>
  <sup v-click>Define intent, steer generation, verify relentlessly, ship confidently.</sup>
</div>
<div mt1 forward:delay-300 v-click>Director mindset, Small scopes, Hard checks, Fast iteration</div>
</h1>

---
src: ./pages/vibe.md
---

---
name: Debugging
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>Debugging </span>
  <span>🐞</span>
  <sup v-click>Finding Errors.</sup>
</div>
<div mt1 forward:delay-300 v-click>we hunt the bugs 🐛</div>
</h1>

---
src: ./pages/debugging.md
---

---
name: Agents
layout: center
---

<h1 flex="~ col">
<div text-2xl origin-top-left transition duration-500 :class="$clicks <= 2 ? 'scale-150' : 'op50'">
  <span v-click>AI </span>
  <span>Agents</span>
  <sup v-click></sup>
</div>
<div mt1 forward:delay-300 v-click>workflows and assistants</div>
</h1>

---
src: ./pages/agent.md
---

---
layout: center
class: text-center
hideInToc: true
---

# Thank You!

## Start Building with AI Responsibly

<div class="mt-8 text-lg opacity-75">

Remember: AI amplifies your capabilities

The quality of outputs depends on the quality of your inputs and oversight

</div>

<div class="mt-12">

**Keep learning, keep iterating, keep improving**

</div>
