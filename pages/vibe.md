---
layout: center
transition: slide-up
hideInToc: true
---

# Vibe Engineering

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">What is Vibe Coding?</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">The Vibe Loop</a>
- <a @click="$slidev.nav.go($nav.currentPage+5)">Prompting Strategy</a>
- <a @click="$slidev.nav.go($nav.currentPage+7)">PRD-Driven Development</a>
- <a @click="$slidev.nav.go($nav.currentPage+9)">Quality Gates</a>
- <a @click="$slidev.nav.go($nav.currentPage+11)">When to Use Vibe Coding</a>
- <a @click="$slidev.nav.go($nav.currentPage+13)">Team Accountability</a>

---
hideInToc: true
class: text-sm
---

# What is Vibe Coding?

<div class="grid grid-cols-2 gap-6">
<div>

## Core Philosophy

<v-clicks>

Vibe coding reframes development as **creative direction rather than syntax authoring**.

**You define:**
- Intent and goals
- Acceptance criteria
- Constraints and boundaries

**AI drafts:**
- Implementation details
- Code structure
- Initial solutions

**You steer:**
- Through iterative refinement
- Via review and validation
- With clear feedback

</v-clicks>

</div>
<div>

<v-click>

## Fundamental Principle

<div class="p-4 bg-gradient-to-r from-blue-50 to-purple-50 dark:from-blue-900 dark:to-purple-900 rounded-lg">

**"You are accountable for what ships, not the model."**

AI proposes, you approve or redirect.

</div>

</v-click>

<v-click>

## Director Mindset

You establish:
- Goals and outcomes
- Constraints and rules
- Success measures

The model proposes solutions within your framework.

</v-click>

</div>
</div>

---
hideInToc: true
---

# Essential Principles

<v-clicks>

<div class="space-y-4">

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Small Scopes**

Tight prompts and focused diffs prevent output sprawl and maintain controllability.

One feature per prompt, one change at a time.

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Context is King**

Well-structured inputs produce well-structured outputs.

Provide complete, relevant context for every prompt.

</div>

</div>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**State Discipline**

Maintain control through:
- Frequent commits
- Rollback points
- Prompt logging

Preserve context, enable fast recovery.

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Relentless Verification**

"Compile errors become behavior bugs"

Every change requires proof through:
- Testing
- Diff review
- Real-world validation

</div>

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# The Vibe Loop

<div class="text-center mb-6">

Core workflow for effective vibe coding

</div>

<v-clicks>

<div class="space-y-3">

<div class="flex items-center gap-2 p-1 pl-4 bg-blue-50 dark:bg-blue-900 rounded">
<div class="text-3xl font-bold text-blue-600 dark:text-blue-300">1</div>
<div class="flex-1">

**Frame the outcome** with clear constraints and success criteria

</div>
</div>

<div class="flex items-center gap-2 p-1 pl-4 bg-green-50 dark:bg-green-900 rounded">
<div class="text-3xl font-bold text-green-600 dark:text-green-300">2</div>
<div class="flex-1">

**Scope the specific change** and define untouchable boundaries

</div>
</div>

<div class="flex items-center gap-2 p-1 pl-4 bg-purple-50 dark:bg-purple-900 rounded">
<div class="text-3xl font-bold text-purple-600 dark:text-purple-300">3</div>
<div class="flex-1">

**Generate code** in one focused pass

</div>
</div>

<div class="flex items-center gap-2 p-1 pl-4 bg-orange-50 dark:bg-orange-900 rounded">
<div class="text-3xl font-bold text-orange-600 dark:text-orange-300">4</div>
<div class="flex-1">

**Run the app** and validate user-facing behavior

</div>
</div>

<div class="flex items-center gap-2 p-1 pl-4 bg-pink-50 dark:bg-pink-900 rounded">
<div class="text-3xl font-bold text-pink-600 dark:text-pink-300">5</div>
<div class="flex-1">

**Review diffs**, run tests, check performance and security

</div>
</div>

<div class="flex items-center gap-2 p-1 pl-4 bg-indigo-50 dark:bg-indigo-900 rounded">
<div class="text-3xl font-bold text-indigo-600 dark:text-indigo-300">6</div>
<div class="flex-1">

**Commit** and document what's next

</div>
</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Vibe Loop in Practice

<div class="grid grid-cols-2 gap-6">
<div>

## The Flow

```mermaid {scale: 0.3}
graph TD
  A[Frame Outcome] --> B[Scope Change]
  B --> C[Generate Code]
  C --> D[Run & Validate]
  D --> E{Behavior OK?}
  E -->|No| F[Refine Prompt]
  F --> C
  E -->|Yes| G[Review Diffs]
  G --> H{Quality OK?}
  H -->|No| I[Fix Issues]
  I --> C
  H -->|Yes| J[Commit]
  J --> K[Document Next]
```

</div>
<div>

<v-click>

## Key Practices

**Before generating:**
- Clear goal statement
- Explicit constraints
- Success criteria defined

**During generation:**
- Single, focused change
- Preserve existing behavior
- Minimal diff size

**After generation:**
- End-to-end testing
- Diff review
- Performance check
- Security audit

</v-click>

</div>
</div>

---
hideInToc: true
---

# Prompting Strategy

Effective prompts function as **compact specifications**

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-gray-50 dark:bg-gray-800 rounded">

**Goal**: User outcome and success criteria

Example: "Add a dark mode toggle that persists user preference across sessions"

</div>

<div class="p-2 bg-gray-50 dark:bg-gray-800 rounded">

**Constraints**: Stack, libraries, style rules

Example: "Use React hooks, Tailwind CSS, localStorage for persistence"

</div>

<div class="p-2 bg-gray-50 dark:bg-gray-800 rounded">

**Context**: Relevant files and data shapes

Example: "Current theme system in src/theme.ts, styles in globals.css"

</div>

<div class="p-2 bg-gray-50 dark:bg-gray-800 rounded">

**Acceptance checks**: Measurable validation points

Example: "Toggle switches theme immediately, preference saved on change, restored on reload"

</div>

<div class="p-2 bg-gray-50 dark:bg-gray-800 rounded">

**Non-goals**: Explicitly out-of-scope elements

Example: "Don't modify existing color palette, don't add theme customization UI"

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Prompt Best Practices

<div class="grid grid-cols-2 gap-6">
<div>

## DO

<v-clicks>

- Request "plans before code"
- One feature per prompt
- Provide complete context
- Use structured formats (Markdown, XML)
- Specify tech stack explicitly
- Include example inputs/outputs
- Set clear boundaries
- Ask for tests alongside code

</v-clicks>

</div>
<div>

## DON'T

<v-clicks>

- Request everything at once
- Assume AI knows your stack
- Skip acceptance criteria
- Leave constraints implicit
- Mix multiple features
- Forget to specify style rules
- Ignore existing patterns
- Trust without verification

</v-clicks>

<v-click>

<div class="mt-4 p-2 bg-yellow-50 dark:bg-yellow-900 rounded">

**Critical**: LLMs are "yes machines" - apply critical thinking to all outputs

</div>

</v-click>

</div>
</div>

---
hideInToc: true
class: text-sm
---

# PRD-Driven Development

Create Product Requirements Documents before coding

<v-clicks>

<div class="grid grid-cols-1 md:grid-cols-3 gap-4 auto-rows-fr">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Step 1: Brainstorm with AI**

Use structured Q&A to explore your idea:
- What problem are you solving?
- Who are the users?
- What are the core features?
- What's the MVP scope?

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**Step 2: Document Specifications**

Create `docs/specs.md` with:
- Project overview and goals
- Feature descriptions
- Component architecture
- Tech stack decisions
- API contracts

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Step 3: Break Down Tasks**

Create `docs/todo.md` with:
- Checklist of implementation tasks
- Dependencies between tasks
- Acceptance criteria per task
- Priority ordering

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# PRD Example Structure

<div class="grid grid-cols-2 gap-6">
<div>

## specs.md

```md
# Project: Task Manager App

## Overview
Simple task management with tags and priorities

## Features
1. Add/edit/delete tasks
2. Tag system for organization
3. Priority levels (high/med/low)
4. Filter by tag and priority

## Tech Stack
- Frontend: React + TypeScript + Vite@latest + React Router
- Styling: Tailwind CSS
- State: React hooks
- Storage: localStorage

## Components
- TaskList: Display all tasks
- TaskForm: Add/edit interface
- TaskFilter: Filter controls
- TaskItem: Individual task display
```

</div>
<div>

## todo.md

```markdown {overflow: scroll}
# Implementation Tasks

## Phase 1: Foundation
- [ ] Setup React project with TypeScript
- [ ] Configure Tailwind CSS
- [ ] Create basic layout structure

## Phase 2: Core Features
- [ ] Implement Task data model
- [ ] Create TaskForm component
- [ ] Build TaskList display
- [ ] Add localStorage persistence

## Phase 3: Enhancements
- [ ] Implement tag system
- [ ] Add priority levels
- [ ] Create filter controls
- [ ] Add tests

## Acceptance
Each task must pass:
- Visual check
- Functionality test
- Code review
```

</div>
</div>

---
hideInToc: true
---

# Quality Gates

Execute in order for every change

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

## 1. Vibe Check

**End-to-end flow validation**
- Does the UI feel right?
- Is the user flow smooth?
- Are there console errors?
- Does it match the intent?

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

## 2. Objective Checks

**Technical validation**
- Review the diff carefully
- Run all tests (unit, integration, e2e)
- Check performance metrics
- Validate against security checklist

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

## 3. Release-Ready

**Production preparation**
- Documentation updated
- Rollback plan defined
- Monitoring configured
- Deployment checklist complete

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Testing in Vibe Coding

<div class="grid grid-cols-2 gap-6">
<div>

## Why Testing Matters

<v-clicks>

**LLMs can fail at understanding specs**

Testing is not optional:
- Guides agent implementation
- Catches specification mismatches
- Enables confident iteration
- Documents expected behavior

**Test-Driven Development**
- Configure and Write tests first
- Let tests guide AI generation
- Tests must pass before proceeding
- Use property-based testing for edge cases

</v-clicks>

</div>
<div>

<v-click>

## Testing Strategy

```markdown
## For Each Feature

1. Unit Tests
   - Test individual functions
   - Mock dependencies
   - Cover edge cases

2. Integration Tests
   - Test component interactions
   - Verify data flow
   - Check API integration

3. End-to-End Tests
   - Test user workflows
   - Validate complete features
   - Browser automation

4. Property Tests
   - Generate random inputs
   - Verify invariants hold
   - Discover edge cases
```

</v-click>

</div>
</div>

---
hideInToc: true
class: text-sm
---

# When to Use Vibe Coding

<div class="grid grid-cols-2 gap-6">
<div>

## Ideal Use Cases

<v-clicks>

- **MVPs and demos**
  - Fast iteration needed
  - Experimentation cost is low

- **UI iterations**
  - Visual refinement
  - Layout adjustments

- **Internal tools**
  - Lower risk tolerance
  - Faster development priority

- **One-off migrations**
  - Well-defined scope
  - Clear success criteria



</v-clicks>

</div>
<div>

- **Prototyping**
  - Exploring feasibility
  - Learning new tech

##### When to Avoid

<v-clicks>

- **Safety-critical systems**
  - Medical devices
  - Financial transactions
  - Infrastructure control

- **Security-sensitive code**
  - Authentication systems
  - Encryption logic
  - Access control

- **Ambiguous requirements and Legacy Systems**
  - Unclear specifications
  - Undefined acceptance criteria
  - Old Codebases

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Team Accountability

Clear roles maintain quality and velocity

<v-clicks>

<div class="space-y-4">

<div class="grid grid-cols-3 gap-2">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

### Product Lead

**Owns:**
- Requirements definition
- Acceptance criteria
- Feature prioritization
- User outcome validation

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

### Builder

**Responsible for:**
- Running the vibe loop
- Keeping diffs small
- Documenting decisions
- Testing all changes
- Maintaining rollback points

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

### Reviewer

**Validates:**
- Behavior correctness
- Risk identification
- Quality standards
- Security compliance
- Performance impact

</div>

</div>

<div class="p-6 bg-orange-50 dark:bg-orange-900 rounded-lg text-center">

**Shared Accountability**: Everyone is responsible for what ships, regardless of who or what wrote the code.

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Safety Guardrails

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-red-50 dark:bg-red-900 rounded">

**Never paste secrets or production data into prompts**

- Use environment variables for API keys
- Sanitize or mock production data
- Redact sensitive information
- Review prompts before sending

</div>

<div class="grid grid-cols-2 gap-2">

<div class="p-2 bg-orange-50 dark:bg-orange-900 rounded">

**Verify Dependencies**

- Audit generated dependencies
- Check licensing compatibility
- Review security advisories
- Pin versions explicitly

</div>

<div class="p-2 bg-yellow-50 dark:bg-yellow-900 rounded">

**Maintain Rollback Paths**

- Frequent git commits
- Tag stable points
- Document recovery steps
- Test rollback procedures

</div>

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Treat AI Output as Untrusted**

All generated code must be:
- Reviewed by humans
- Validated through tests
- Checked for security issues
- Verified against requirements

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Security Checklist

Essential security validations for AI-generated code

<v-clicks>

<div class="grid grid-cols-2 gap-2">

<div class="space-y-3">

<div class="p-3 bg-red-50 dark:bg-red-900 rounded">

- [ ] No hardcoded API keys or secrets
- [ ] Environment variables used correctly
- [ ] Secrets not logged or exposed

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

- [ ] HTTPS for all API calls
- [ ] TLS/SSL properly configured
- [ ] Certificate validation enabled

</div>

<div class="p-3 bg-yellow-50 dark:bg-yellow-900 rounded">

- [ ] HTML form inputs validated
- [ ] SQL injection prevention
- [ ] XSS attack mitigation
- [ ] CSRF protection implemented

</div>

</div>

<div class="space-y-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

- [ ] Authentication implemented correctly
- [ ] Authorization checks in place
- [ ] Session management secure

</div>

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

- [ ] Sensitive data not in browser storage
- [ ] Data encryption at rest
- [ ] Secure data transmission

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

- [ ] Dependency vulnerability scan
- [ ] Outdated packages updated
- [ ] Known CVEs addressed

</div>

</div>

</div>

</v-clicks>

---
hideInToc: true
layout: two-cols
---

# Context Management

Effective context = better AI outputs

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Provide Complete Context**

Include in your prompts:
- Relevant file contents
- Data structure definitions
- API contracts and schemas
- Existing patterns and conventions
- Related component interfaces

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**Focus on Features, Not Projects**

- Make feature-level changes
- Avoid project-wide refactoring
- Maintain clear scope boundaries
- One concern per change

</div>
</div>
</v-clicks>

::right::

<v-clicks>

<div class="space-y-4 mt-22 ml-4">
<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Index Your Project**

Help agents understand existing patterns:
- Use tools like Repomix to pack codebases
- Create architecture documentation
- Maintain coding standards docs
- Document design decisions

</div>

<div class="p-2 bg-orange-50 dark:bg-orange-900 rounded">

**Maintain Conversation Logs**

Document your vibe coding sessions:
- Record prompts and responses
- Add commentary about reasoning
- Explain unusual decisions
- Create searchable knowledge base

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Project Rules & Conventions

Store coding standards for consistent AI output

<v-clicks>


<div class="space-y-4">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Configuration Files**

Different tools, same concept:
- Cursor: `.cursor/rules/`
- Aider: `.aider.conf.yml`
- Custom: `.ai-rules.md`

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**What to Include**

- Tech stack and versions
- Coding style preferences
- Architecture patterns
- Testing requirements
- Security guidelines
- Performance standards
- Documentation format
- Details you want the AI to follow strictly

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Generate with AI**

Use AI to create initial rule sets:
```
"Based on this codebase, generate coding
standards and conventions that should be
followed for new code. Include style,
patterns, testing, and documentation rules."
```

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Tool Selection

Choose the right AI coding tool for your workflow

<v-clicks>

<div class="grid grid-cols-2 gap-2">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Cursor**
- VSCode-based editor
- Free and paid plans
- Extensive token budgets
- Good for beginners
- Great IDE integration

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**Windsurf**
- VSCode alternative
- Agentic features
- Flow-optimized
- Modern interface
- Active development

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Aider**
- Terminal-focused
- Code-first developers
- Git integration
- Model-agnostic
- Open source

</div>

<div class="p-2 bg-orange-50 dark:bg-orange-900 rounded">

**OpenHands**
- Docker-based
- Open source
- Self-hostable
- Full autonomy
- Research-oriented

</div>

</div>

<div class="mt-4 p-2 bg-gray-50 dark:bg-gray-800 rounded text-center">

**Model Recommendations**: Claude Sonnet 4 and Gemini 2.5 Pro excel at coding tasks (Opus and GPT-5)

</div>

</v-clicks>

---
hideInToc: true
---

# Structured Design Patterns

Build systems in layers for better AI collaboration

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Separate Engine from Policy**

Use sequential prompting:
1. Build core functionality first (engine)
2. Add proper encapsulation
3. Expose via CLI or REST API (policy)

This prevents mixing concerns and enables focused changes.

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**Incremental Complexity**

Build foundations before adding layers:
- Core data models first
- Business logic second
- API layer third
- UI last

Avoid jumping between architectural layers in single prompts.

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Example: Building a Task Manager**

```markdown
Prompt 1: Create Task data model with CRUD operations
Prompt 2: Add tag system and filtering logic
Prompt 3: Build REST API endpoints
Prompt 4: Create React components
Prompt 5: Add persistence layer
```

Each step validates before proceeding.

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Advanced Techniques

<div class="grid grid-cols-2 gap-6">
<div>

## Multi-Model Validation

<v-clicks>

Use different models to validate outputs:

**Brainstorming**: GPT-4, Claude
**Implementation**: Gemini 2.5 Pro, Claude Sonnet
**Review**: Different model than implementation
**Documentation**: Specialized for clarity

Cross-validation catches:
- Specification misunderstandings
- Implementation bugs
- Edge cases
- Alternative approaches

</v-clicks>

</div>
<div>

<v-click>

## Rate Limit Management

**Problem**: Models have usage limits

**Solutions**:
- Monitor token consumption
- Switch models when throttled
- Use OpenRouter for model access
- Cache common responses
- Batch similar requests

**Cost Optimization**:
- Use smaller models for simple tasks
- Reserve premium models for complex work
- Track spending per feature
- Set budget alerts

</v-click>

</div>
</div>

---
hideInToc: true
---

# Karpathy's Take on Vibe Coding

<div class="flex justify-center items-center h-full">

<Tweet id="1886192184808149383" />

</div>

---
hideInToc: true
---

# Documentation & Knowledge Preservation

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-blue-50 dark:bg-blue-900 rounded">

**Maintain Prompt Logs**

Record every significant prompt with interspersed commentary:
- What you asked and why
- What worked and what didn't
- Design decisions and trade-offs
- Lessons learned

This becomes invaluable documentation for your future self and team members.

</div>

<div class="p-2 bg-green-50 dark:bg-green-900 rounded">

**Document Design Intent**

Explain **why** behind unusual decisions:
- Performance trade-offs
- Security considerations
- Compatibility requirements
- Future extensibility plans

AI can generate code, but you must preserve the reasoning.

</div>

<div class="p-2 bg-purple-50 dark:bg-purple-900 rounded">

**Create Knowledge Artifacts**

Build reusable documentation:
- Common patterns and solutions
- Tested prompt templates
- Architecture decision records
- Integration guides
- Troubleshooting playbooks

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Fundamental Principles Summary

<v-clicks>

<div class="space-y-6">

<div class="flex items-start gap-2">
<div class="text-3xl">1</div>
<div class="flex-1 text-xl">

**Verification over trust**

Always review AI-generated code before deployment. Testing is mandatory.

</div>
</div>

<div class="flex items-start gap-2">
<div class="text-3xl">2</div>
<div class="flex-1 text-xl">

**Incremental complexity**

Build foundations first. Avoid jumping between architectural layers.

</div>
</div>

<div class="flex items-start gap-2">
<div class="text-3xl">3</div>
<div class="flex-1 text-xl">

**Embrace failure gracefully**

Errors guide agents toward corrections. Use them as learning opportunities.

</div>
</div>

<div class="flex items-start gap-2">
<div class="text-3xl">4</div>
<div class="flex-1 text-xl">

**Context is king**

Well-structured inputs produce well-structured outputs. Invest in context.

</div>
</div>

<div class="flex items-start gap-2">
<div class="text-3xl">5</div>
<div class="flex-1 text-xl">

**Human remains accountable**

You bear responsibility for deployed code, not the AI. Own your outputs.

</div>
</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Key Takeaways

<v-clicks>

<div class="space-y-4">

<div class="p-2 bg-gradient-to-r from-blue-50 to-purple-50 dark:from-blue-900 dark:to-purple-900 rounded-lg">

**Vibe coding is creative direction, not syntax authoring**

You define intent, AI drafts implementations, you steer through iteration.

</div>

<div class="p-2 bg-gradient-to-r from-green-50 to-blue-50 dark:from-green-900 dark:to-blue-900 rounded-lg">

**Small scopes and relentless verification**

Tight prompts, focused diffs, comprehensive testing—maintain control.

</div>

<div class="p-2 bg-gradient-to-r from-purple-50 to-pink-50 dark:from-purple-900 dark:to-pink-900 rounded-lg">

**Testing is not optional**

LLMs can misunderstand specifications. Tests guide and validate.

</div>

<div class="p-2 bg-gradient-to-r from-orange-50 to-red-50 dark:from-orange-900 dark:to-red-900 rounded-lg">

**You are accountable for what ships**

AI is a tool. You're the craftsperson. Own the quality.

</div>

<div class="p-2 bg-gradient-to-r from-yellow-50 to-orange-50 dark:from-yellow-900 dark:to-orange-900 rounded-lg">

**Good engineering fundamentals remain essential**

Testing, documentation, security, and thoughtful design matter more than ever.

</div>

</div>

</v-clicks>

---
layout: center
class: text-center
hideInToc: true
---

# Resources

<div class="grid grid-cols-2 gap-8 mt-8 text-left">
<div>

## Guides

- [Awesome Claude Vibe Coding Guide](https://awesomeclaude.ai/vibe-coding-guide)
- [AI Code Guide by Automata](https://github.com/automata/aicodeguide)

## Tools

- [Cursor](https://cursor.sh)
- [Windsurf](https://codeium.com/windsurf)
- [Aider](https://aider.chat)
- [OpenHands](https://github.com/All-Hands-AI/OpenHands)

</div>
<div>

## Best Practices

- Maintain prompt logs
- Document design decisions
- Create reusable patterns
- Build knowledge artifacts

## Remember

"AI capabilities grow rapidly, but fundamentals of good software engineering remain essential."

</div>
</div>
