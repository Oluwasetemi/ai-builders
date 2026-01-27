---
layout: center
transition: slide-up
hideInToc: true
---

# Prompt Engineering

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">Module Overview</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">Learning Objectives</a>
- <a @click="$slidev.nav.go($nav.currentPage+3)">Prompt Basics</a>
- <a @click="$slidev.nav.go($nav.currentPage+5)">Core Prompting Techniques</a>
- <a @click="$slidev.nav.go($nav.currentPage+11)">Advanced Prompting Patterns</a>
- <a @click="$slidev.nav.go($nav.currentPage+13)">Practical Examples</a>
- <a @click="$slidev.nav.go($nav.currentPage+15)">Key Takeaways</a>

---
hideInToc: true
---

# Module Overview

Mastering prompt engineering for building AI applications

<v-clicks>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Be Clear and Direct**
Write specific, unambiguous instructions

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Use Examples**
Show the AI what you want with concrete examples

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Let AI Think**
Use chain-of-thought for complex problems

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Structure with XML**
Organize complex prompts with clear tags

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**Role Assignment**
Give AI context about its role and expertise

</div>

<div class="p-3 bg-indigo-50 dark:bg-indigo-900 rounded">

**Response Prefilling**
Guide output format by starting the response

</div>

<div class="p-3 bg-cyan-50 dark:bg-cyan-900 rounded">

**Chain Complex Tasks**
Break large tasks into smaller, connected prompts

</div>

<div class="p-3 bg-teal-50 dark:bg-teal-900 rounded">

**Long Context Handling**
Manage large inputs effectively

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Learning Objectives

By the end of this module, you will be able to:

<v-clicks>

1. **Write** clear, specific prompts that produce consistent results

2. **Apply** core prompting techniques:
   - Zero-shot and few-shot prompting
   - Chain-of-thought reasoning
   - XML structuring

3. **Structure** complex prompts using examples and role assignments

4. **Chain** multiple prompts together for sophisticated workflows

5. **Evaluate** and iterate on prompts to improve output quality

</v-clicks>

---
hideInToc: true
---

# Prompt Basics

## Elements of a Good Prompt

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Instruction**
Clear command telling AI what to do (Write, Generate, Explain, Refactor, Debug)

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Context**
Background information, project details, tech stack, constraints

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Input Data**
The specific content to process (code, text, requirements)

</div>

<div class="p-4 bg-orange-50 dark:bg-orange-900 rounded">

**Output Format**
How you want the result structured (JSON, markdown, code with comments)

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Prompt Design Principles

<div class="grid grid-cols-2 gap-6">
<div>

## Best Practices

<v-clicks>

**Start Simple**
- Begin with basic prompts
- Iterate and refine
- Add complexity gradually

**Be Specific**
- More detail = better results
- Avoid vague language
- State exact requirements

**Provide Context**
- Relevant background info
- Tech stack details
- Project constraints

</v-clicks>

</div>
<div>

## What to Avoid

<v-clicks>

**Imprecise Instructions**
- ❌ "Make it better"
- ✅ "Add error handling and input validation"

**Negative Framing**
- ❌ "Don't use var"
- ✅ "Use const and let"

**Missing Context**
- ❌ "Create a form"
- ✅ "Create a React registration form with TypeScript validation"

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Core Prompting Techniques

<div class="grid grid-cols-2 gap-4">

<v-clicks>

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Zero-shot Prompting**
Direct instruction without examples

```markdown
Create a TypeScript function that
validates email addresses.
```

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Few-shot Prompting**
Provide examples to guide output

```markdown
Convert to camelCase:
Input: "user_name" → Output: "userName"
Input: "first_name" → Output: "firstName"
Input: "api_key" → Output:
```

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Chain-of-Thought**
Ask AI to explain reasoning

```markdown
Debug this code. First, explain what
it does, then identify the bug, and
finally suggest a fix.
```

</div>

<div class="p-4 bg-orange-50 dark:bg-orange-900 rounded">

**XML Structuring**
Organize complex prompts

```xml
<context>Building a React app</context>
<task>Create authentication hook</task>
<requirements>
- JWT token handling
- Auto-refresh
</requirements>
```

</div>

</v-clicks>

</div>

---
hideInToc: true
---

# Using Examples Effectively

<div class="grid grid-cols-2 gap-6">
<div>

## One-Shot Example

```markdown
## Task
Write commit messages following
conventional commits.

## Example
feat: add user authentication

Implements JWT-based auth with
login and registration endpoints

## Your Turn
Generate a commit message for:
[describe your changes]
```

</div>
<div>

## Multi-Shot Examples

```markdown
## Task
Generate API error messages.

## Examples
400: "Invalid email format"
401: "Authentication required"
404: "User not found"
500: "Internal server error"

## Generate for
Status code: 403
```

</div>
</div>

<v-click>

<div class="mt-6 p-4 bg-yellow-50 dark:bg-yellow-900 rounded">

**Key Insight:** Examples show desired format, style, and level of detail better than lengthy descriptions

</div>

</v-click>

---
hideInToc: true
---

# Chain-of-Thought Prompting

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**What It Is**
Asking AI to show its reasoning process step-by-step before providing the final answer

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**When to Use**
- Complex debugging
- Architecture decisions
- Multi-step problems
- Code refactoring

</div>

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

**Example Prompt**

```markdown
I have a performance issue in my React app.
Before suggesting solutions:
1. Analyze what might be causing the slowdown
2. Identify the most likely culprits
3. Then recommend specific fixes

[paste code]
```

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Role Assignment & System Prompts

<div class="grid grid-cols-2 gap-6">
<div>

## Giving AI a Role

<v-clicks>

**Effective Roles:**
- "As a senior React developer..."
- "As a security expert..."
- "As a code reviewer..."
- "As a TypeScript specialist..."

**Why It Works:**
- Focuses AI's knowledge domain
- Sets appropriate tone
- Guides response style

</v-clicks>

</div>
<div v-click>

## Example

```markdown
You are a senior backend engineer
specializing in Node.js and Express.

Review this API endpoint for:
- Security vulnerabilities
- Performance issues
- Best practice violations

[paste code]
```

**Result:** More focused, expert-level feedback

</div>
</div>

---
hideInToc: true
---

# XML Tags for Structure

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Why XML Tags?**
Clearly separate different parts of complex prompts

</div>

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

```xml
<context>
Building an e-commerce checkout flow with React and TypeScript
</context>

<current_code>
[paste existing code]
</current_code>

<task>
Add validation for:
- Credit card number (Luhn algorithm)
- CVV (3-4 digits)
- Expiration date (not in past)
</task>

<requirements>
- Return user-friendly error messages
- Validate on blur and submit
- Support multiple card types
</requirements>

<output_format>
TypeScript functions with JSDoc comments
</output_format>
```

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Response Prefilling

<div class="grid grid-cols-2 gap-6">
<div>

## What It Is

<v-clicks>

Start the AI's response to guide:
- Output format
- Structure
- Tone
- First steps

**Benefits:**
- More consistent outputs
- Skip preamble
- Control format precisely

</v-clicks>

</div>
<div v-click>

## Example

```markdown
Generate a React component for
user profile display.

Start your response with:

import React from 'react';
import { User } from './types';

interface ProfileProps {
```

**Result:** AI continues from your starting point

</div>
</div>

---
hideInToc: true
---

# Prompt Chaining

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**What It Is**
Breaking complex tasks into sequential prompts where output of one becomes input for the next

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Example Chain:**
1. **Prompt 1:** "List the API endpoints needed for a todo app"
2. **Prompt 2:** "Generate Express.js routes for: [output from 1]"
3. **Prompt 3:** "Create TypeScript types for the responses from: [output from 2]"
4. **Prompt 4:** "Write integration tests for: [output from 2]"

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Benefits:**
- Manage complexity
- Higher quality at each step
- Easier to debug and refine
- Better handling of large tasks

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Long Context Tips

<div class="grid grid-cols-2 gap-6">
<div>

## Managing Large Inputs

<v-clicks>

**Strategies:**

1. **Prioritize relevant content**
   - Don't paste entire codebase
   - Include only related files

2. **Use clear markers**
   - Label sections clearly
   - Use file paths as headers

3. **Summarize when possible**
   - Describe instead of pasting
   - Reference documentation

</v-clicks>

</div>
<div v-click>

## Example Structure

```markdown
## Files

### src/components/Auth.tsx
[relevant code only]

### src/utils/validation.ts
[relevant code only]

## Issue
Authentication fails on page refresh

## What I've tried
- Checked localStorage
- Verified token format
- Tested API endpoint
```

</div>
</div>

---
hideInToc: true
---

# Practical Example: Code Generation

<div class="grid grid-cols-2 gap-6">
<div>

## Poor Prompt

```markdown
Create a form
```

**Issues:**
- Too vague
- No context
- No requirements
- No format specified

</div>
<div>

## Better Prompt

```markdown
<role>You are a React developer</role>

<task>
Create a user registration form
</task>

<requirements>
- Email and password fields
- Client-side validation
- TypeScript types
- Accessible (ARIA labels)
- Submit handler
</requirements>

<tech_stack>
- React 18
- TypeScript
- Tailwind CSS
</tech_stack>

<output_format>
Functional component with hooks
</output_format>
```

</div>
</div>

---
hideInToc: true
---

# Practical Example: Debugging

```markdown
## Context
Building a Next.js 14 app with server actions

## Problem
Form submission returns 500 error

## Code
<server_action>
[paste server action code]
</server_action>

<component>
[paste form component]
</component>

## Error Message
```
Error: Cannot read property 'id' of undefined
```

## Debugging Steps Taken
1. Verified form data structure
2. Checked database connection
3. Added console.logs

## Question
Analyze the code above and:
1. Identify where the error originates
2. Explain why it's happening
3. Provide a fix with explanation
```

---
hideInToc: true
---

# Advanced Prompting Techniques

<div class="text-sm">

Explore these advanced techniques for specialized use cases:

<div class="grid grid-cols-3 gap-2 mt-4">

<v-clicks>

<div class="p-2 border-2 rounded">

**Pattern Recognition**
- [Zero-shot Prompting](https://www.promptingguide.ai/techniques/zeroshot)
- [Few-shot Prompting](https://www.promptingguide.ai/techniques/fewshot)
- [Meta Prompting](https://www.promptingguide.ai/techniques/meta)

</div>

<div class="p-2 border-2 rounded">

**Reasoning & Logic**
- [Chain-of-Thought](https://www.promptingguide.ai/techniques/cot)
- [Self-Consistency](https://www.promptingguide.ai/techniques/consistency)
- [Tree of Thoughts](https://www.promptingguide.ai/techniques/tot)

</div>

<div class="p-2 border-2 rounded">

**Knowledge & Context**
- [Generate Knowledge](https://www.promptingguide.ai/techniques/knowledge)
- [Retrieval Augmented](https://www.promptingguide.ai/techniques/rag)
- [Prompt Chaining](https://www.promptingguide.ai/techniques/prompt_chaining)

</div>

<div class="p-2 border-2 rounded">

**Tool Integration**
- [ReAct](https://www.promptingguide.ai/techniques/react)
- [Program-Aided](https://www.promptingguide.ai/techniques/pal)
- [Automatic Reasoning](https://www.promptingguide.ai/techniques/art)

</div>

<div class="p-2 border-2 rounded">

**Optimization**
- [Automatic Prompt Engineer](https://www.promptingguide.ai/techniques/ape)
- [Active-Prompt](https://www.promptingguide.ai/techniques/activeprompt)
- [Directional Stimulus](https://www.promptingguide.ai/techniques/dsp)

</div>

<div class="p-2 border-2 rounded">

**Advanced Patterns**
- [Reflexion](https://www.promptingguide.ai/techniques/reflexion)
- [Multimodal CoT](https://www.promptingguide.ai/techniques/multimodalcot)
- [Graph Prompting](https://www.promptingguide.ai/techniques/graph)

</div>

</v-clicks>

</div>

</div>

<v-click>

<div class="mt-4 p-3 bg-gray-100 dark:bg-gray-800 rounded">

**Resource:** Explore all techniques at [Prompt Engineering Guide](https://www.promptingguide.ai/techniques)

</div>

</v-click>

<style>
p {
  --uno: text-xs;
}
</style>

---
hideInToc: true
---

# Real-World Prompting Workflow

```mermaid {scale: 0.5}
graph TB
  A[Define Task] --> B[Write Initial Prompt]
  B --> C[Get AI Response]
  C --> D{Quality Check}
  D -->|Good| E[Use Output]
  D -->|Needs Work| F[Analyze Issues]
  F --> G[Refine Prompt]
  G --> C
  E --> H{Works in Practice?}
  H -->|Yes| I[Save as Template]
  H -->|No| F
```

<v-click>

<div class="mt-6 p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Remember:** Prompt engineering is iterative. Your first prompt rarely produces perfect results.

</div>

</v-click>

---
hideInToc: true
---

# Practical Patterns for Development

<div class="grid grid-cols-2 gap-6">
<div>

## Code Generation Pattern

```markdown
<role>Senior [language] developer</role>

<context>
[Project description]
[Tech stack]
[Existing patterns to follow]
</context>

<task>
[Specific feature to build]
</task>

<requirements>
- Requirement 1
- Requirement 2
- Requirement 3
</requirements>

<constraints>
- Must use existing utilities
- Follow project conventions
- Include error handling
</constraints>

<output>
Complete, tested code with comments
</output>
```

</div>
<div>

## Code Review Pattern

```markdown
<role>Experienced code reviewer</role>

<code_to_review>
[paste code]
</code_to_review>

<review_criteria>
1. Security vulnerabilities
2. Performance issues
3. Best practices
4. Edge cases
5. Code readability
</review_criteria>

<format>
For each issue found:
- Severity (high/medium/low)
- Description
- Suggested fix
- Reasoning
</format>
```

</div>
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

**Clarity beats cleverness**
Simple, direct prompts often work better than complex ones

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">2️⃣</div>
<div class="flex-1 text-xl">

**Examples are powerful**
Show don't tell - use few-shot prompting for consistent outputs

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">3️⃣</div>
<div class="flex-1 text-xl">

**Structure complex prompts**
Use XML tags, roles, and clear sections for better results

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">4️⃣</div>
<div class="flex-1 text-xl">

**Iterate and refine**
Prompt engineering is a skill - practice and improve over time

</div>
</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Additional Resources

<div class="grid grid-cols-2 gap-6">
<div>

## Learning Resources

- [Prompt Engineering Guide - Basics](https://www.promptingguide.ai/introduction/basics)
- [Prompt Elements](https://www.promptingguide.ai/introduction/elements)
- [General Tips](https://www.promptingguide.ai/introduction/tips)
- [All Techniques](https://www.promptingguide.ai/techniques)

## Recommended Watching

- [Advanced Prompting Strategies](https://www.youtube.com/watch?v=ED2H_y6dmC8)
- [Prompt Engineering Deep Dive](https://www.youtube.com/watch?v=S-4DrLHtL1s)

</div>
<div>

## Practice Exercises

1. **Refactor a prompt** from your recent work
   - Add structure
   - Include examples
   - Compare results

2. **Create a prompt chain** for a multi-step task
   - Plan the sequence
   - Test each step
   - Refine connections

3. **Build a prompt library**
   - Save your best prompts
   - Document what works
   - Share with team

</div>
</div>
