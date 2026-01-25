---
layout: center
transition: slide-up
hideInToc: true
---

# Product Owner Mindset

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">Module Overview</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">Learning Objectives</a>
- <a @click="$slidev.nav.go($nav.currentPage+3)">User Discovery</a>
- <a @click="$slidev.nav.go($nav.currentPage+4)">Problem Framing</a>
- <a @click="$slidev.nav.go($nav.currentPage+5)">Feature Prioritization</a>
- <a @click="$slidev.nav.go($nav.currentPage+6)">User Flows</a>

---
hideInToc: true
---

# Module Overview

Think strategically before coding

<v-clicks>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**User Discovery**
Understanding who your users are and what they need

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Problem Framing**
Clearly defining the problem you're solving

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Value Proposition**
Articulating why your solution matters

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Feature Prioritization**
Deciding what to build first

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**User Flows**
Mapping user interactions

</div>

<div class="p-3 bg-indigo-50 dark:bg-indigo-900 rounded">

**Minimal Lovable Product**
Defining what makes your MVP worth using

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Learning Objectives

By the end of this module, you will be able to:

<v-clicks>

<div class="space-y-4 mt-6">

<div class="flex items-start gap-3">
<div class="text-2xl">1</div>
<div class="flex-1">

**Define a clear problem statement and user persona for your project**

</div>
</div>

<div class="flex items-start gap-3">
<div class="text-2xl">2</div>
<div class="flex-1">

**Create a simple product scope outlining core features vs. optional features**

</div>
</div>

<div class="flex items-start gap-3">
<div class="text-2xl">3</div>
<div class="flex-1">

**Draft a basic user flow illustrating how users interact with your product**

</div>
</div>

<div class="flex items-start gap-3">
<div class="text-2xl">4</div>
<div class="flex-1">

**Translate at least one user need into a functional requirement for your build**

</div>
</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# User Discovery

Understanding your users is the foundation

<div class="grid grid-cols-2 gap-6">
<div>

## Key Questions

<v-clicks>

- Who are your users?
- What are their goals?
- What challenges do they face?
- What motivates them?
- What would delight them?

</v-clicks>

</div>
<div>

<v-click>

## Example Persona

```markdown
Name: Alex, Software Developer
Age: 28
Goal: Ship features faster
Pain: Context switching between tools

Needs:
- Streamlined workflow
- Fewer manual steps
- Quick feedback loops
```

</v-click>

</div>
</div>

---
hideInToc: true
---

# Problem Framing

A well-defined problem leads to focused solutions

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded-lg">

## Problem Statement Template

**[User persona]** needs **[goal]** because **[pain point]**.

</div>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

### Good Example

"Junior developers need AI best practices because current resources are scattered."

</div>

<div class="p-3 bg-red-50 dark:bg-red-900 rounded">

### Poor Example

"Build an AI tool for developers."

Too vague.

</div>

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Feature Prioritization

Decide what to build first

<v-clicks>

<div class="grid grid-cols-3 gap-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

### Must Have

Essential for launch

- User authentication
- Core workflow
- Basic CRUD

</div>

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

### Should Have

Important but not critical

- Search
- Filtering
- Export

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

### Nice to Have

Enhance but can wait

- Dark mode
- Analytics
- Sharing

</div>

</div>

<div class="mt-4 p-4 bg-orange-50 dark:bg-orange-900 rounded-lg">

## RICE Framework

**R**each × **I**mpact × **C**onfidence / **E**ffort

Prioritize features with highest RICE score

</div>

</v-clicks>

---
hideInToc: true
---

# User Flows

Map the user journey

<div class="grid grid-cols-2 gap-6">
<div>

## Flow Structure

<v-clicks>

1. **Entry** - Where users start
2. **Actions** - What users do
3. **Decisions** - Choices made
4. **Outcomes** - Results
5. **Exit** - End point

</v-clicks>

</div>
<div>

<v-click>

```mermaid {scale: 0.6}
graph TD
    A[Visit app] --> B{Logged in?}
    B -->|No| C[Login]
    B -->|Yes| D[Dashboard]
    C --> D
    D --> E[Create task]
    E --> F[Task saved]
```

</v-click>

</div>
</div>

---
hideInToc: true
class: text-sm
---

# Minimal Lovable Product

Build something users will love

<div class="grid grid-cols-2 gap-6">
<div>

## MVP vs MLP

<v-clicks>

**MVP**
- Barely functional
- Minimum requirements
- Feels incomplete

**MLP**
- Delightful to use
- Polished core experience
- Users want more

</v-clicks>

</div>
<div>

<v-click>

## What Makes It Lovable?

- Smooth onboarding
- Clear immediate value
- One thing done exceptionally
- Fast and responsive
- Helpful errors

**Focus:** 2-3 features with exceptional UX > 10 mediocre features

</v-click>

</div>
</div>

---
hideInToc: true
class: text-sm
---

# User Needs to Requirements

From needs to buildable features

<v-clicks>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

### User Need

"Track daily tasks without complexity"

**Pain:**
- Too many features
- Takes too long to add task
- Unclear priorities

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

### Functional Requirements

1. Add task in 2 clicks
2. Show top 5 priorities
3. Simple high/low priority
4. One-click completion
5. Mobile-responsive

</div>

</div>

<div class="mt-4 p-3 bg-purple-50 dark:bg-purple-900 rounded-lg">

**Acceptance Criteria:**
- Add task in < 5 seconds
- 3+ tasks completed per session
- < 2% error rate

</div>

</v-clicks>

---
hideInToc: true
---

# Product Building Workflow

<v-clicks>

<div class="grid grid-cols-2 gap-3">

<div class="flex items-center gap-2 p-2 bg-blue-50 dark:bg-blue-900 rounded">
<div class="text-2xl font-bold">1</div>
<div>**Discover** users and needs</div>
</div>

<div class="flex items-center gap-2 p-2 bg-green-50 dark:bg-green-900 rounded">
<div class="text-2xl font-bold">2</div>
<div>**Define** the problem</div>
</div>

<div class="flex items-center gap-2 p-2 bg-purple-50 dark:bg-purple-900 rounded">
<div class="text-2xl font-bold">3</div>
<div>**Prioritize** features</div>
</div>

<div class="flex items-center gap-2 p-2 bg-orange-50 dark:bg-orange-900 rounded">
<div class="text-2xl font-bold">4</div>
<div>**Map** user flows</div>
</div>

<div class="flex items-center gap-2 p-2 bg-pink-50 dark:bg-pink-900 rounded">
<div class="text-2xl font-bold">5</div>
<div>**Translate** to requirements</div>
</div>

<div class="flex items-center gap-2 p-2 bg-indigo-50 dark:bg-indigo-900 rounded">
<div class="text-2xl font-bold">6</div>
<div>**Build** your MLP</div>
</div>

</div>

</v-clicks>

---
layout: center
class: text-center
hideInToc: true
---

# Key Takeaways

<v-clicks>

<div class="space-y-6 mt-8">

<div class="text-xl">

**Think before you code** - Strategy prevents wasted effort

</div>

<div class="text-xl">

**Users come first** - Build what they need

</div>

<div class="text-xl">

**Start small, focus on love** - MLP beats bloated MVP

</div>

<div class="text-xl">

**Iterate based on feedback** - First version is a hypothesis

</div>

</div>

</v-clicks>
