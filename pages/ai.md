---
layout: center
transition: slide-up
hideInToc: true
---

# AI

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">Module Overview</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">Learning Objectives</a>
- <a @click="$slidev.nav.go($nav.currentPage+3)">Machine Learning & Core Concepts</a>
- <a @click="$slidev.nav.go($nav.currentPage+9)">How AI Systems Work</a>
- <a @click="$slidev.nav.go($nav.currentPage+11)">Best Practices</a>
- <a @click="$slidev.nav.go($nav.currentPage+18)">AI for Development</a>
- <a @click="$slidev.nav.go($nav.currentPage+24)">Ethics & Responsibility</a>
- <a @click="$slidev.nav.go($nav.currentPage+28)">Key Takeaways</a>

---
hideInToc: true
---

# Module Overview

<div class="grid grid-cols-2 gap-8">
<div>

## What You'll Learn

- How modern AI systems work
- AI best practices & patterns
- Effective AI collaboration
- Quality assurance & verification
- Ethics & responsible AI use

</div>
<div>

## Module Structure

1. Understanding AI Systems
2. AI Best Practices
3. Hands-on Development
4. Evaluation & Quality Control
5. Ethics & Safety

</div>
</div>

---
layout: two-cols
hideInToc: true
---

# Learning Objectives

By the end of this module, you will be able to:

<v-clicks>

1. **Explain** how modern AI systems generate outputs and identify their limitations

2. **Apply** at least 3 AI best practices
   - Structured input
   - Verification loops
   - Iteration cycles

3. **Use** AI tools to generate, refine, and evaluate working project components

4. **Evaluate** AI-assisted outputs for correctness, bias, and usability

</v-clicks>

::right::

<div v-click class="mt-16 p-6 bg-blue-50 dark:bg-blue-900 rounded-lg">

## Key Skills

- Critical thinking
- AI tool proficiency
- Quality assessment
- Ethical awareness
- Iterative refinement

</div>

---
hideInToc: true
---

# Machine Learning & Core Concepts

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Machine Learning**
Teaching software to recognize patterns from data. Unlike deterministic programs, ML models are probabilistic—given the same input, outputs may vary.

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Deterministic vs. Probabilistic**
- Traditional software is deterministic: same input → same output
- AI models are probabilistic: learn patterns rather than following explicit code
- Same input may produce different outputs based on learned probabilities

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Deep Learning**
Neural networks with many layers enabling complex pattern recognition and understanding.

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Neural Networks & Architecture

<div class="grid grid-cols-2 gap-6">
<div>

## What are Neural Networks?

<v-clicks>

Interconnected layers of neurons that process information to learn from examples.

**Network Layers:**
1. **Input layer** - Converts data into numerical representations (tokens)
2. **Hidden layers** - Process patterns using weights and activation functions
3. **Output layer** - Produces final predictions (logits → probabilities)

</v-clicks>

</div>
<div>

<v-click>

```mermaid {scale: 0.6}
graph TB
  A[Input Layer<br/>Tokenization] --> B[Hidden Layer 1<br/>Pattern Recognition]
  B --> C[Hidden Layer 2<br/>Feature Extraction]
  C --> D[Hidden Layer N<br/>Complex Patterns]
  D --> E[Output Layer<br/>Predictions]
  style A fill:#e3f2fd
  style E fill:#c8e6c9
```

</v-click>

<v-click>

<div class="mt-4 p-3 bg-yellow-50 dark:bg-yellow-900 rounded text-sm">

**Key Insight:** More layers = "deeper" learning = more complex patterns

</div>

</v-click>

</div>
</div>

---
hideInToc: true
---

# Training Process

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">

**Pretraining**
Teaching networks to recognize patterns in large datasets by compressing internet text into adjustable model parameters (weights and biases).

</div>

<div class="grid grid-cols-2 gap-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Training Loop:**
1. **Forward Pass** - Input flows through network layers
2. **Loss Function** - Measures prediction accuracy
3. **Backpropagation** - Computes gradients
4. **Gradient Descent** - Updates weights/biases

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Epoch**
One complete pass through the entire training dataset. Models typically train for multiple epochs.

</div>

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Tokenization**
Breaking text into smaller units (tokens), then mapping each to numerical values. Uses algorithms like Byte Pair Encoding (BPE).

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Transformer Architecture

<div class="grid grid-cols-2 gap-6">
<div>

## Key Concepts

<v-clicks>

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded mb-4">

**Transformers**
Efficient language models processing entire input sequences simultaneously (not sequentially). Foundation of modern LLMs.

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded mb-4">

**Embeddings**
Numerical vectors representing words. Similar words have similar vectors in high-dimensional space.

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Self-Attention**
Mechanism allowing models to focus on different input parts when generating output.

Example: "The cat sat on it" → understands "it" refers to "cat"

</div>

</v-clicks>

</div>
<div>

<v-click>

## Why Transformers Matter

```markdown
Traditional Sequential Models:
Process word → by → word → slowly

Transformers:
Process all words simultaneously
✓ Faster training
✓ Better context understanding
✓ Scales efficiently
```

</v-click>

<v-click>

<div class="mt-6 p-4 bg-orange-50 dark:bg-orange-900 rounded">

**Impact:** Enabled GPT, BERT, Claude, and other modern AI systems

</div>

</v-click>

</div>
</div>

---
hideInToc: true
---

# Model Refinement & Deployment

<v-clicks>

<div class="space-y-4">

<div class="grid grid-cols-2 gap-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Fine-tuning**
Adjusting pretrained models using smaller, high-quality domain-specific datasets for specific tasks.

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**RLHF**
(Reinforcement Learning from Human Feedback)
Humans rank responses → trains reward model → guides outputs

</div>

</div>

<div class="grid grid-cols-3 gap-4">

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Temperature**
Controls randomness:
- Low (0.0-0.3): Deterministic
- Medium (0.5-0.7): Balanced
- High (0.8-1.0): Creative

</div>

<div class="p-4 bg-orange-50 dark:bg-orange-900 rounded">

**Model Distillation**
Training smaller "student" models to mimic larger "teacher" models for efficiency.

</div>

<div class="p-4 bg-pink-50 dark:bg-pink-900 rounded">

**Inference**
Applying trained models to new inputs for predictions/outputs.

</div>

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Quality & Performance

<div class="grid grid-cols-2 gap-6">
<div>

## Evaluation

<v-clicks>

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded mb-4">

**Evals (Evaluations)**
Testing models against tasks with known answers using:
- Standardized benchmarks
- Custom domain-specific tests
- Real-world performance metrics

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Scaling Laws**
Research showing model performance improves predictably as:
- Model size increases
- Training data grows
- Compute resources expand

</div>

</v-clicks>

</div>
<div>

<v-click>

## Why This Matters

**For Developers:**
- Understand model capabilities
- Choose appropriate model sizes
- Set realistic expectations
- Optimize cost vs. performance

</v-click>

<v-click>

<div class="mt-6 p-4 bg-yellow-50 dark:bg-yellow-900 rounded">

**Remember:** Bigger isn't always better. Choose models based on your specific needs and constraints.

</div>

</v-click>

</div>
</div>

---
hideInToc: true
---

# How AI Systems Work

<div class="grid grid-cols-2 gap-6">
<div>

## The Basics

<v-clicks>

- **Large Language Models (LLMs)** are trained on massive text datasets
- They predict the most likely next token based on patterns
- No true "understanding" - pattern matching at scale
- Context window limits what they can "remember"

</v-clicks>

</div>
<div>

## Key Concepts

```mermaid {scale: 0.5}
graph TB
  A[User Input] --> B[Tokenization]
  B --> C[Model Processing]
  C --> D[Token Prediction]
  D --> E[Output Generation]
  E --> F[Response]
```

<v-click>

**Remember:** AI systems don't "know" things - they generate based on probability distributions learned from training data.

</v-click>

</div>
</div>

---
hideInToc: true
---

# AI Limitations

Understanding what AI can and cannot do

<v-clicks>

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Hallucinations** | May generate false or nonsensical information | Verify all outputs, especially facts & code |
| **Context Windows** | Limited memory of conversation | Provide relevant context in each prompt |
| **Training Data Cutoff** | No knowledge of recent events | Supplement with current information |
| **Bias** | Reflects biases in training data | Critical evaluation and diverse perspectives |
| **No Real Understanding** | Pattern matching, not reasoning | Human oversight and validation |
| **Inconsistency** | Different outputs for same input | Test multiple times, establish patterns |

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Extending AI Capabilities

How AI systems interact with external tools and data


<div class="grid grid-cols-2 gap-4">

<v-clicks>

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Tool Calling (Function Calling)**

AI can invoke external functions and APIs to perform actions beyond text generation.

**Examples:**
- Search databases
- Fetch real-time data
- Execute code
- Make API calls
- Read/write files

**Use Case:** "Get current weather for Lagos" → AI calls weather API

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Skills**

Reusable AI capabilities packaged as executable modules. Skills extend AI functionality for specific tasks.

**Examples:**
- Code review workflows
- Git commit generation
- Documentation creation
- Testing automation

**Format:** Often defined in `.skill` files with prompts and instructions

</div>

</v-clicks>

</div>


---
hideInToc: true
---

# Extending AI Capabilities

How AI systems interact with external tools and data


<div class="grid grid-cols-2 gap-4">
<v-clicks>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**MCP (Model Context Protocol)**

Open standard for connecting AI systems to external data sources and tools. Enables AI to access:
- Databases
- File systems
- APIs
- Cloud services
- Custom integrations

**Benefit:** Standardized way to give AI access to your data and tools

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Context Management**

Providing relevant information to AI for better responses.

**Types:**
- **Conversation context:** Previous messages
- **Codebase context:** Relevant files and code
- **Domain context:** Project-specific knowledge
- **External context:** Documentation, APIs

**Key:** More relevant context = better AI output

</div>

</v-clicks>

</div>


---
layout: center
class: text-center
hideInToc: true
---

# Best Practice 1

## Structured Input

<div class="text-left max-w-2xl mx-auto mt-8">

Well-structured prompts lead to better outputs

```markdown
## Context
I'm building a user authentication system for a web app.

## Task
Create a function to validate email addresses.

## Requirements
- Check format validity
- Block disposable email domains
- Return descriptive error messages

## Output Format
TypeScript function with JSDoc comments
```

</div>

---
hideInToc: true
---

# Best Practice 2: Verification Loops

<div class="grid grid-cols-2 gap-6">
<div>

## The Process

<v-clicks>

1. **Generate** - Get initial output from AI
2. **Review** - Check for accuracy & quality
3. **Test** - Run code, verify logic
4. **Refine** - Provide feedback for improvements
5. **Repeat** - Until output meets standards

</v-clicks>

</div>
<div>

```mermaid {scale: 0.5}
graph TD
  A[AI Generates Output] --> B{Quality Check}
  B -->|Pass| C[Accept & Use]
  B -->|Fail| D[Identify Issues]
  D --> E[Refine Prompt]
  E --> A
  C --> F[Monitor in Production]
  F --> G{Issues Found?}
  G -->|Yes| D
  G -->|No| H[Success]
```

</div>
</div>

<v-click>

<div class="mt-4 p-4 bg-yellow-50 dark:bg-yellow-900 rounded">

**Pro Tip:** Never deploy AI-generated code without testing and understanding it first.

</div>

</v-click>

---
hideInToc: true
---

# Best Practice 3: Iteration Cycles

<div class="text-center mb-8">

Start simple, refine progressively

</div>

<v-clicks>

<div class="grid grid-cols-3 gap-4">

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

### Iteration 1
**Basic functionality**
- Core feature
- Happy path only
- Minimal validation

</div>

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

### Iteration 2
**Enhanced version**
- Error handling
- Edge cases
- Input validation

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

### Iteration 3
**Production ready**
- Performance optimization
- Security hardening
- Full test coverage

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Practical AI Usage Patterns

<div class="grid grid-cols-2 gap-6">
<div>

## Code Generation

```ts
// Prompt: "Create a debounce function"
function debounce<T extends (...args: any[]) => any>(
  func: T,
  wait: number
): (...args: Parameters<T>) => void {
  let timeout: NodeJS.Timeout | null = null;

  return function(...args: Parameters<T>) {
    if (timeout) clearTimeout(timeout);
    timeout = setTimeout(() => {
      func(...args);
    }, wait);
  };
}
```

</div>
<div>

## Code Review

<v-clicks>

Ask AI to:
- Identify potential bugs
- Suggest improvements
- Check for security issues
- Optimize performance
- Ensure best practices

**But remember:** AI suggestions aren't always correct. Use your judgment.

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# AI for Debugging

<div class="grid grid-cols-2 gap-6">
<div>

## The Approach

<v-clicks>

1. **Describe the problem clearly**
   - Expected behavior
   - Actual behavior
   - Error messages

2. **Provide context**
   - Relevant code
   - Environment details
   - Steps to reproduce

3. **Analyze suggestions**
   - Understand the reasoning
   - Test incrementally
   - Verify the fix

</v-clicks>

</div>
<div v-click>

## Example Prompt

```markdown
## Bug Description
My React component re-renders infinitely

## Code
[paste component code]

## Error
Maximum update depth exceeded

## What I've Tried
- Added useEffect dependencies
- Checked for state mutations
- Reviewed parent component

## Environment
React 18.2, TypeScript 5.0
```

</div>
</div>

---
hideInToc: true
---

# AI for Documentation

<v-clicks>

<div class="space-y-5">

<div class="p-3 bg-gray-50 dark:bg-gray-800 rounded">

**Generate JSDoc Comments**

AI can create comprehensive documentation for your functions, but review for accuracy

</div>

<div class="p-3 bg-gray-50 dark:bg-gray-800 rounded">

**Write README Files**

Provide project context and have AI draft documentation - then refine with your insights

</div>

<div class="p-3 bg-gray-50 dark:bg-gray-800 rounded">

**Create API Documentation**

Generate API docs from code, but verify examples actually work

</div>

<div class="p-3 bg-yellow-50 dark:bg-yellow-900 rounded">

**Warning:** AI-generated documentation can be outdated or inaccurate. Always validate.

</div>

</div>

</v-clicks>

---
layout: two-cols
hideInToc: true
---

# Data Handling with AI

## Best Practices

<v-clicks>

1. **Never expose sensitive data**
   - Remove API keys
   - Anonymize user data
   - Strip PII before sharing

2. **Understand data retention**
   - Check AI provider policies
   - Use enterprise options if needed
   - Consider data residency

3. **Validate AI outputs**
   - Don't trust data processing blindly
   - Cross-check transformations
   - Test edge cases

</v-clicks>

::right::

<div v-click class="mt-8">

## Example: Safe Data Sharing

```javascript
// DON'T DO THIS
const query = `
  Fix this:
  API_KEY=sk_live_abc123xyz
  DB_PASS=mySecretPassword123
`;

// DO THIS
const query = `
  Fix this authentication flow:
  API_KEY=REDACTED
  DB_PASS=REDACTED

  [paste code logic only]
`;
```

</div>

---
hideInToc: true
---

# Evaluating AI Outputs

<div class="grid grid-cols-3 gap-4">

<div v-click class="p-4 border-2 border-green-500 rounded">

### Correctness

- Does it work?
- Handles edge cases?
- Meets requirements?
- Passes tests?

</div>

<div v-click class="p-4 border-2 border-blue-500 rounded">

### Quality

- Readable code?
- Follows conventions?
- Well-structured?
- Maintainable?

</div>

<div v-click class="p-4 border-2 border-purple-500 rounded">

### Ethics

- Free of bias?
- Respects privacy?
- Secure & safe?
- Accessible?

</div>

</div>

<v-click>

<div class="mt-8 p-6 bg-red-50 dark:bg-red-900 rounded-lg">

## Critical Evaluation Framework

Always ask: **Would I ship this to production?** If not, iterate until the answer is yes.

</div>

</v-click>

---
hideInToc: true
class: text-sm
---

# Identifying Bias in AI Outputs

<v-clicks>

<div class="space-y-4">

<div class="px-2 py-3 bg-orange-50 dark:bg-orange-900 rounded">

**Representation Bias**
- Does the output assume a particular demographic?
- Are diverse perspectives included?

</div>

<div class="px-2 py-3 bg-orange-50 dark:bg-orange-900 rounded">

**Cultural Bias**
- Are cultural assumptions made?
- Is language inclusive and appropriate?

</div>

<div class="px-2 py-3 bg-orange-50 dark:bg-orange-900 rounded">

**Technical Bias**
- Does it assume specific tech stacks or tools?
- Are accessibility considerations included?

</div>

<div class="px-2 py-3 bg-green-50 dark:bg-green-900 rounded">

**Mitigation:** Actively review outputs through an equity lens. Request diverse perspectives in your prompts.

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Safety Best Practices

<div class="grid grid-cols-2 gap-6">
<div>

## Security Considerations

<v-clicks>

- **Never trust AI-generated code blindly**
- Review for common vulnerabilities
  - SQL injection
  - XSS attacks
  - CSRF vulnerabilities
  - Authentication bypasses
- Use static analysis tools
- Conduct security testing
- Follow OWASP guidelines

</v-clicks>

</div>
<div>

## Code Review Checklist

<v-clicks>

- [ ] Input validation present?
- [ ] Error handling implemented?
- [ ] Secrets properly managed?
- [ ] Authentication/authorization correct?
- [ ] Data sanitization in place?
- [ ] Rate limiting considered?
- [ ] Dependencies up to date?
- [ ] Tests covering security cases?

</v-clicks>

</div>
</div>

---
hideInToc: true
class: text-sm
---

# AI in Creative Problem Solving

<v-clicks>

<div class="space-y-6">

<div class="px-2 py-3 bg-blue-50 dark:bg-blue-900 rounded-lg">

## Brainstorming
Use AI to generate multiple solution approaches, then evaluate which fits your needs best

</div>

<div class="px-2 py-3 bg-green-50 dark:bg-green-900 rounded-lg">

## Architecture Design
Discuss trade-offs and get suggestions for system design - but make final decisions yourself

</div>

<div class="px-2 py-3 bg-purple-50 dark:bg-purple-900 rounded-lg">

## Learning New Technologies
Ask for explanations, examples, and best practices - accelerate your learning curve

</div>

<div class="px-2 py-3 bg-yellow-50 dark:bg-yellow-900 rounded-lg">

## Remember
AI is a tool to augment your creativity, not replace it. The best solutions combine AI capabilities with human insight.

</div>

</div>

</v-clicks>

<style>
h2 {
  --uno: text-lg;
}
p {
  --uno: m-1 p-1;
}
</style>

---
hideInToc: true
---

# Workflow Integration

<div class="grid grid-cols-2 gap-6">
<div>

## Daily Development Flow

```mermaid {scale: 0.4}
graph TD
    A[Plan Feature] --> B[Draft with AI]
    B --> C[Review & Refine]
    C --> D[Test Locally]
    D --> E{Tests Pass?}
    E -->|No| F[Debug with AI]
    F --> C
    E -->|Yes| G[Code Review]
    G --> H{Approved?}
    H -->|No| C
    H -->|Yes| I[Deploy]
```

</div>
<div>

## AI-Enhanced Tasks

<v-clicks>

- **Planning:** Outline approaches
- **Coding:** Generate boilerplate
- **Testing:** Create test cases
- **Debugging:** Identify issues
- **Refactoring:** Suggest improvements
- **Documentation:** Draft docs
- **Learning:** Explain concepts

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Model Limitations Deep Dive

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">

**Hallucinations**
AI may confidently state incorrect information. Always verify facts, APIs, and code functionality.

</div>

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">

**Outdated Information**
Training data has a cutoff date. Recent libraries, frameworks, or best practices may not be reflected.

</div>

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">

**Context Length Limits**
Long conversations or large codebases may exceed context windows, causing information loss.

</div>

<div class="p-4 bg-gray-100 dark:bg-gray-800 rounded">

**Lack of Domain Expertise**
AI has broad knowledge but may lack deep expertise in specialized domains without proper context.

</div>

</div>

</v-clicks>

---
layout: two-cols
hideInToc: true
---

# Hands-On Exercise

## Build a Feature with AI

<v-clicks>

**Task:** Create a task management component

**Requirements:**
1. Add/delete/complete tasks
2. Filter by status
3. Persist to localStorage
4. TypeScript types
5. Unit tests

**Process:**
- Use AI for initial generation
- Apply verification loops
- Iterate for improvements
- Evaluate final output

</v-clicks>

::right::

<div v-click class="mt-8 space-y-4">

## Evaluation Criteria

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Functionality:** Does it work as specified?

</div>

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Code Quality:** Is it maintainable?

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Testing:** Are edge cases covered?

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Process:** Did you follow best practices?

</div>

</div>

---
hideInToc: true
---

# Maintaining Quality

<div class="grid grid-cols-2 gap-8">
<div>

## Human Oversight

<v-clicks>

**Critical Review Points:**
- Architecture decisions
- Security implementations
- Performance optimizations
- User experience design
- Accessibility compliance

AI suggests, humans decide

</v-clicks>

</div>
<div>

## Quality Gates

<v-clicks>

1. **Code Review**
   - Peer review all AI-generated code

2. **Automated Testing**
   - Unit, integration, e2e tests

3. **Static Analysis**
   - Linters, type checkers, security scanners

4. **Manual Testing**
   - User acceptance testing

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Efficiency with AI

<v-clicks>

<div class="space-y-6">

<div class="flex items-start gap-4">
<div class="text-4xl">⚡</div>
<div class="flex-1">

**Faster Prototyping**
Quickly generate initial implementations to test ideas and gather feedback

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-4xl">🔄</div>
<div class="flex-1">

**Reduced Boilerplate**
Let AI handle repetitive code structures while you focus on unique logic

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-4xl">📚</div>
<div class="flex-1">

**Learning Acceleration**
Get instant explanations and examples for new concepts or technologies

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-4xl">🎯</div>
<div class="flex-1">

**Focus on High-Value Work**
Automate routine tasks to spend more time on complex problem-solving

</div>
</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Ethics & Responsibility

<div class="grid grid-cols-2 gap-6">
<div>

## Ethical Considerations

<v-clicks>

- **Transparency**
  - Disclose AI usage when appropriate

- **Accountability**
  - Take responsibility for outputs

- **Fairness**
  - Ensure inclusive, unbiased results

- **Privacy**
  - Protect user and company data

- **Sustainability**
  - Consider environmental impact

</v-clicks>

</div>
<div v-click>

## Developer Responsibility

You are accountable for:
- Code you deploy
- Features you ship
- Bugs you introduce
- Security you implement

AI is a tool. You're the craftsperson.

<div class="mt-6 p-4 bg-red-50 dark:bg-red-900 rounded">

**Remember:** "AI generated it" is not an excuse for poor quality or harmful outputs.

</div>

</div>
</div>

---
hideInToc: true
---

# Common Pitfalls

<div class="grid grid-cols-2 gap-4">

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Over-Reliance
Blindly accepting AI suggestions without understanding them

</div>

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Prompt Laziness
Vague prompts lead to poor outputs

</div>

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Skipping Tests
Assuming AI-generated code is correct

</div>

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Ignoring Context
Not providing enough background information

</div>

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Security Neglect
Not reviewing for vulnerabilities

</div>

<div v-click class="p-4 bg-red-50 dark:bg-red-900 rounded">

## Copy-Paste Coding
Not understanding generated code

</div>

</div>

---
hideInToc: true
---

# Advanced AI Techniques

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Chain of Thought Prompting**
Ask AI to explain its reasoning step-by-step before providing a solution

</div>

<div class="p-4 bg-green-50 dark:bg-green-900 rounded">

**Few-Shot Learning**
Provide examples of desired input/output patterns to guide AI responses

</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900 rounded">

**Role-Based Prompting**
Frame requests with specific roles: "As a security expert, review this code..."

</div>

<div class="p-4 bg-orange-50 dark:bg-orange-900 rounded">

**Constraint Setting**
Specify exact requirements: technologies, patterns, length, format

</div>

</div>

</v-clicks>

---
layout: two-cols
hideInToc: true
class: text-sm
---

# Real-World Example

## API Integration

<v-clicks>

**Scenario:** Integrate a payment API

**Step 1:** Research
- Prompt: "Explain Stripe API integration best practices"

**Step 2:** Generate
- Prompt: "Create TypeScript functions for Stripe checkout"

**Step 3:** Review
- Check error handling
- Verify security practices
- Test edge cases

**Step 4:** Iterate
- Refine based on requirements
- Add proper validation
- Implement webhook handling

</v-clicks>

::right::

<div v-click="10" class="mt-8">

```ts {*|1-3|5-12|14-20|*}
// AI-generated starting point
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_KEY);

// After review & refinement
async function createCheckout(
  amount: number,
  currency: string
): Promise<CheckoutSession> {
  // Added validation
  if (amount <= 0) throw new Error('Invalid');
  if (!ALLOWED_CURRENCIES.includes(currency))
    throw new Error('Currency not supported');

  // Enhanced error handling
  try {
    return await stripe.checkout.sessions.create({
      // configuration
    });
  } catch (error) {
    logger.error('Stripe error', error);
    throw new PaymentError(error);
  }
}
```

</div>

---
hideInToc: true
class: text-sm
---

# Testing AI-Generated Code

<div class="grid grid-cols-2 gap-6">
<div>

## Test Strategy

<v-clicks>

1. **Unit Tests**
   - Test individual functions
   - Mock dependencies

2. **Integration Tests**
   - Test component interactions
   - Verify data flow

3. **Edge Cases**
   - Null values
   - Empty inputs
   - Boundary conditions

4. **Error Scenarios**
   - Invalid inputs
   - Network failures
   - Permission issues

</v-clicks>

</div>
<div v-click>

## Example Test Cases

```ts
describe('AI Generated Function', () => {
  it('handles valid input', () => {
    // Test happy path
  });

  it('throws on invalid input', () => {
    // Test error cases
  });

  it('handles edge cases', () => {
    // Test boundaries
  });

  it('maintains data integrity', () => {
    // Test state management
  });
});
```

**Don't just test if it works - test if it fails gracefully**

</div>
</div>

---
hideInToc: true
---

# AI Tool Ecosystem

<div class="grid grid-cols-4 gap-3 text-sm">

<div v-click class="p-2 border-2 rounded">

### IDEs & Editors
- [Cursor](https://cursor.sh)
- [Windsurf](https://codeium.com/windsurf)
- [Zed](https://zed.dev)
- [Orchids](https://orchids.ai)
- [Google Antigravity](https://cloud.google.com/products/gemini/code-assist)

</div>

<div v-click class="p-2 border-2 rounded">

### Browser-Based
- [Bolt.new](https://bolt.new)
- [Lovable](https://lovable.dev)
- [v0 by Vercel](https://v0.dev)
- [Replit](https://replit.com)
- [Firebase Studio](https://firebase.google.com/docs/data-connect/studio)

</div>

<div v-click class="p-2 border-2 rounded">

### Terminal Tools
- [Claude Code](https://www.anthropic.com/claude)
- [aider](https://aider.chat)
- [Warp](https://www.warp.dev)
- [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli)
- [Codename Goose](https://github.com/square/goose)

</div>

<div v-click class="p-2 border-2 rounded">

### Code Assistants
- [GitHub Copilot](https://github.com/features/copilot)
- [Amazon Q Developer](https://aws.amazon.com/q/developer)
- [Augment Code](https://www.augmentcode.com)
- [Continue](https://continue.dev)
- [Cline/Roo Code](https://github.com/cline/cline)

</div>

<div v-click class="p-2 border-2 rounded">

### Chat Interfaces
- [ChatGPT](https://chat.openai.com)
- [Claude](https://claude.ai)
- [Gemini](https://gemini.google.com)
- [Perplexity](https://www.perplexity.ai)

</div>

<div v-click class="p-2 border-2 rounded">

### Mobile Apps
- [VibeCode](https://vibecode.app)
- [Rork](https://rork.ai)

</div>

<div v-click class="p-2 border-2 rounded">

### Specialized
- [Napkins.dev](https://napkins.dev) (screenshot to code)
- [Superdesign.dev](https://superdesign.dev) (design agent)
- [CodeGuide](https://codeguide.dev) (documentation)

</div>

<div v-click class="p-2 border-2 rounded">

### Local & Open Source
- [Dyad](https://github.com/dyad-ai/dyad)
- [MyCoder.ai](https://mycoder.ai)
- [opencode](https://github.com/opencodeai/opencode)
- [avante.nvim](https://github.com/yetone/avante.nvim)

</div>

</div>

<v-click>

<div class="text-sm mt-2 p-2 bg-gray-100 dark:bg-gray-800 rounded-lg">

**Choose tools based on:**

- Your workflow needs, Security & privacy policies
- Cost considerations, Integration capabilities

**Resources:** [Comprehensive Vibe Coding Tools Directory](https://awesomeclaude.ai/vibe-coding-tools)

</div>

</v-click>

<style>
p,b {
  --uno: m-1 p-1 text-sm;
}
</style>

---
hideInToc: true
---

# Prompt Engineering Basics

<v-clicks>

<div class="space-y-4">

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

**Be Specific**
"Create a React button" vs "Create a reusable TypeScript React button component with hover states, loading indicator, and accessibility attributes"

</div>

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

**Provide Context**
Include relevant information about your project, tech stack, and requirements

</div>

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

**Set Constraints**
Specify what you don't want as well as what you do want

</div>

<div class="p-4 bg-gray-50 dark:bg-gray-800 rounded">

**Request Format**
Specify exactly how you want the output formatted

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Assessment Methods

<div class="grid grid-cols-2 gap-6">
<div>

## Evaluation Criteria

<v-clicks>

**Practical Project**
- Build a feature using AI assistance
- Document your process
- Demonstrate best practices

**Code Review**
- Review AI-generated code
- Identify issues and improvements
- Present findings

**Written Reflection**
- Discuss limitations you encountered
- Describe your evaluation process
- Explain ethical considerations

</v-clicks>

</div>
<div>

## Peer Evaluation

<v-clicks>

**What to assess:**
- Prompt engineering quality
- Verification thoroughness
- Code quality & testing
- Documentation clarity
- Ethical awareness

**Feedback framework:**
- What worked well?
- What could be improved?
- Alternative approaches?
- Lessons learned?

</v-clicks>

</div>
</div>

---
hideInToc: true
---

# Additional Resources

<div class="grid grid-cols-2 gap-6">
<div>

## Learning Materials

- [Lee Robinson on AI](https://leerob.com/ai)
- [LLM Course by Maxime Labonne](https://github.com/mlabonne/llm-course)
- [OpenAI Documentation](https://platform.openai.com/docs)
- [Anthropic Claude Guides](https://docs.anthropic.com)
- [GitHub Copilot Best Practices](https://docs.github.com/en/copilot)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)

## Industry Tools

- [GitHub Copilot](https://github.com/features/copilot)
- [Cursor IDE](https://cursor.sh)
- [ChatGPT](https://chat.openai.com) / [Claude](https://claude.ai)
- [Vercel AI SDK](https://sdk.vercel.ai)
- [LangChain Framework](https://www.langchain.com)

</div>
<div>

## Best Practice Guides

- [OWASP AI Security](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Google's AI Principles](https://ai.google/responsibility/principles/)
- [Microsoft Responsible AI](https://www.microsoft.com/en-us/ai/responsible-ai)
- [IEEE Ethics Guidelines](https://standards.ieee.org/industry-connections/ec/autonomous-systems/)
- [ACM Code of Ethics](https://www.acm.org/code-of-ethics)

## Community Resources

- [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA)
- [Hugging Face Community](https://huggingface.co/community)
- [AI Engineering Summit](https://www.ai.engineer/)
- [Awesome LLM Projects](https://github.com/Hannibal046/Awesome-LLM)
- [ArXiv AI Papers](https://arxiv.org/list/cs.AI/recent)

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

**AI is a powerful tool, not a replacement for developers**
Understanding, judgment, and responsibility remain human

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">2️⃣</div>
<div class="flex-1 text-xl">

**Always verify, test, and validate AI outputs**
Never deploy code you don't understand or haven't tested

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">3️⃣</div>
<div class="flex-1 text-xl">

**Use structured approaches: clear prompts, verification loops, iterations**
Systematic methods lead to better results

</div>
</div>

<div class="flex items-start gap-4">
<div class="text-3xl">4️⃣</div>
<div class="flex-1 text-xl">

**Consider ethics, bias, and safety in all AI interactions**
Build responsibly and inclusively

</div>
</div>

</div>

</v-clicks>

---
layout: center
class: text-center
hideInToc: true
---

# Questions & Discussion

<div class="text-xl mt-12">

What challenges have you faced with AI tools?

What best practices resonate most with you?

How will you apply these concepts in your projects?

</div>

<div class="mt-16">

**Let's discuss your experiences and insights**

</div>
