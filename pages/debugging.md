---
layout: center
transition: slide-up
hideInToc: true
---

# Debugging

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">Module Overview</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">Learning Objectives</a>
- <a @click="$slidev.nav.go($nav.currentPage+3)">The Debugging Approach</a>
- <a @click="$slidev.nav.go($nav.currentPage+4)">Practical Examples</a>
- <a @click="$slidev.nav.go($nav.currentPage+6)">Key Takeaways</a>

---
hideInToc: true
---

# Module Overview

Mastering AI-assisted debugging for efficient problem-solving

<v-clicks>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Describe the Problem Clearly**
Expected vs actual behavior with error messages

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Provide Context**
Relevant code, environment details, and reproduction steps

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Analyze Suggestions**
Understand the reasoning behind proposed fixes

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Test Incrementally**
Apply fixes one at a time and verify results

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**Verify the Fix**
Ensure the solution works and doesn't introduce new issues

</div>

<div class="p-3 bg-indigo-50 dark:bg-indigo-900 rounded">

**Document the Solution**
Record what worked for future reference

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Learning Objectives

By the end of this module, you will be able to:

<v-clicks>

1. **Structure** debugging prompts with clear problem descriptions and context

2. **Provide** complete information for effective AI assistance:
   - Relevant code snippets
   - Environment details
   - Reproduction steps
   - Error messages

3. **Evaluate** AI-suggested fixes critically:
   - Understand the reasoning
   - Test incrementally
   - Verify solutions work

4. **Apply** systematic debugging approaches:
   - Isolate the problem
   - Form hypotheses
   - Test solutions
   - Prevent regressions

5. **Document** debugging processes and solutions for future reference

</v-clicks>

---
hideInToc: true
---

# The Debugging Approach

<div class="grid grid-cols-2 gap-6">
<div>

## 1. Describe the Problem Clearly

<v-clicks>

**Include:**
- Expected behavior
- Actual behavior
- Error messages (exact text)
- When it occurs
- What triggers it

**Example:**
"My React component should display user data, but shows 'undefined' instead. Console error: 'Cannot read property of undefined'"

</v-clicks>

</div>
<div>

## 2. Provide Context

<v-clicks>

**Include:**
- Relevant code
- Environment details
- Steps to reproduce
- What you've tried

**Environment Details:**
- Framework versions
- Browser/Node version
- Operating system
- Build tools

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# The Debugging Approach (continued)

<div class="grid grid-cols-2 gap-6">
<div>

## 3. Analyze Suggestions

<v-clicks>

**Questions to Ask:**
- Why does this fix work?
- What was causing the bug?
- Are there edge cases?
- Could this break something else?

**Don't Just Copy-Paste:**
- Understand the reasoning
- Learn the underlying concept
- Consider alternatives

</v-clicks>

</div>
<div>

## 4. Test Incrementally & Verify

<v-clicks>

**Testing Strategy:**
1. Apply fix in isolation
2. Test the specific bug scenario
3. Test related functionality
4. Check for new issues
5. Verify edge cases

**Verification:**
- Does it solve the original problem?
- Does it work in all scenarios?
- Are there performance impacts?
- Is the code maintainable?

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Example Prompt: AI-Generated Code Bug

<div class="text-sm">

## Bug Description
AI generated a chat component but messages aren't streaming - they appear all at once after completion

## Code (AI-Generated)
```javascript
async function getChatResponse(prompt) {
  const response = await fetch('/api/chat', {
    method: 'POST',
    body: JSON.stringify({ prompt }),
    headers: { 'Content-Type': 'application/json' }
  });

  const data = await response.json();
  return data.message; // AI missed streaming implementation!
}
```

## Expected vs Actual
**Expected:** Text streams word-by-word like ChatGPT
**Actual:** Entire response appears at once after 5+ seconds

## What I've Tried
- Asked AI to "add streaming" - it added comments, not actual streaming
- Verified API supports SSE - it does
- Checked network tab - response comes as single chunk

## Environment
- Next.js 14 with App Router
- OpenAI API with streaming enabled
- Using AI code assistant (GitHub Copilot)

</div>

---
hideInToc: true
---

# Example Prompt: AI Hallucinated API Method

<div class="text-sm">

## Bug Description
AI suggested using `anthropic.messages.stream()` but method doesn't exist - getting "stream is not a function" error

## AI-Suggested Code
```javascript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

// AI hallucinated this method!
const stream = await anthropic.messages.stream({
  model: 'claude-3-5-sonnet-20241022',
  messages: [{ role: 'user', content: prompt }],
});
```

## Error
```
TypeError: anthropic.messages.stream is not a function
    at getChatResponse (api/chat/route.ts:12:45)
```

## What I've Tried
- Asked AI to fix it - suggested same non-existent method
- Checked Anthropic docs - found actual method is `messages.create()` with `stream: true`
- AI kept insisting the method exists in newer versions (it doesn't)

## Environment
- @anthropic-ai/sdk v0.27.0
- Node.js 20.x
- AI assistant: Claude Code

## Context
Asked AI: "Add streaming to Anthropic API call" without providing docs

</div>

---
hideInToc: true
---

# Key Takeaways

<v-clicks>

<div class="space-y-6">

<div class="flex items-start gap-4">
<div class="text-3xl">1️⃣</div>
<div class="flex-1 text-xl">

**Clear problem description is critical**
The better you describe the issue, the better AI can help

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">2️⃣</div>
<div class="flex-1 text-xl">

**Context is everything**
Provide relevant code, environment, and what you've already tried

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">3️⃣</div>
<div class="flex-1 text-xl">

**Understand, don't just apply**
Learn why the fix works to prevent similar bugs

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">4️⃣</div>
<div class="flex-1 text-xl">

**Test thoroughly**
Verify the fix works and doesn't create new problems

</div>
</div>

</div>

</v-clicks>
