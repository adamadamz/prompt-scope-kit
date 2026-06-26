---
name: prompt-writer-skill
description: Create concise, executable, domain-scoped prompts for product research, documents, design, code development, market analysis, and iterative AI workflows. Use when the user asks to write, refine, split, standardize, or turn an idea into a reusable prompt, prompt template, anchor prompt, segment prompt, total prompt, inherited prompt, AI task brief, loop workflow, coding instruction, research instruction, staged validation prompt, or prompt-library entry. For iOS apps, App Store, Apple Search Ads, subscriptions, Swift, SwiftUI, StoreKit, widgets, notifications, and Apple ecosystem work, load the iOS Apple ecosystem reference.
---

# Prompt Writer

## Purpose

Turn an unclear goal into a compact, executable prompt that tells an AI agent what to produce, what to avoid, what resources to reuse, which standards to follow, and how to validate each loop stage.

Optimize for:

- Clear task boundary.
- Low token cost.
- Reuse before custom work.
- Concrete output format.
- Explicit validation and stop conditions.
- Reusable anchor prompts for multi-step work.

## Domain Scope First

Before writing the prompt, define the business or technical domain. A prompt is incomplete if it lacks direction and boundaries.

Use this domain block:

```text
Business / technical scope:
- Domain:
- Target platform:
- User / buyer:
- Business goal:
- In scope:
- Out of scope:
- Required standards:
- Validation signal:
```

Domain references:

| Domain | Reference | Read when |
|---|---|---|
| iOS / Apple ecosystem | `references/ios-apple-ecosystem.md` | The prompt involves iOS apps, Swift, SwiftUI, App Store, Apple Search Ads, StoreKit, subscriptions, widgets, notifications, Apple review, or Apple platform growth |

For future domains, add one reference file per scope, for example `references/wechat.md`, `references/wechat-mini-program.md`, or `references/wechat-mini-game.md`. Keep each scope narrow and do not mix unrelated platform rules in the main skill.

## Anchor Prompt Pattern

For multi-step work, write a fixed first prompt as the anchor. Later prompts should inherit that anchor by reference instead of copying the full scope every time.

Use this when:

- A project needs several prompt rounds.
- The domain, direction, standards, and boundaries stay the same.
- Only the stage task changes.
- Repeating the full context would waste tokens.

### Anchor Prompt

The first prompt should define fixed scope and direction:

```text
Anchor: [anchor-name]

Fixed scope and direction:
- Domain:
- Target platform:
- User / buyer:
- Business goal:
- In scope:
- Out of scope:
- Required standards:
- Reuse rules:
- Loop / validation rules:

Use this anchor as the fixed context for all follow-up segment prompts unless explicitly overridden.
```

### Segment Prompt

Later prompts should only reference the anchor and state the concrete task:

```text
Inherit anchor: [anchor-name].

Segment task:
[Specific requirement for this stage.]

Output:
[Expected artifact.]

Acceptance criteria:
- [...]
```

Chinese shorthand is allowed:

```text
沿用《[anchor-name]》总提示词的固定范围和方向。本段只处理：[具体任务]。
```

Do not use anchor inheritance when the platform, business direction, audience, or standards have changed. In that case, create a new anchor.

## Prompt Writing Workflow

### 1. Identify Task Type

Classify the prompt before writing it:

| Task type | Prompt focus |
|---|---|
| Document / report | Objective, audience, source scope, table of contents, concise Markdown output |
| Product / market analysis | Market, users, competitors, positioning, validation metrics, decision verdict |
| Design / UI | User workflow, screen states, design system, assets, responsive checks |
| Code development | Existing repo patterns, component/library reuse, minimal implementation, tests |
| Debug / review | Reproduction, evidence, suspected break point, risk, smallest fix |
| Loop workflow | Stage gates, acceptance criteria, feedback inputs, when to continue or stop |

If the user request spans multiple types, write the prompt in stages instead of one overloaded prompt.

### 2. State the Role Only When Useful

Use a role when it changes output quality:

```text
You are a senior iOS subscription growth lead...
You are a pragmatic React engineer...
You are a product-market strategist for indie App Store products...
```

Avoid decorative roles that do not change decisions.

### 3. Define the Job in One Sentence

Start with a direct task:

```text
Create a Markdown market positioning report for FaithFlow, focused on App Store validation strategy for an indie developer.
```

Do not start with long background unless the task cannot be understood without it.

### 4. Add Only Necessary Context

Keep context short and decision-relevant:

- Product name and target user.
- Current stage.
- Known constraints.
- Required references or competitors.
- Success metric.

Do not paste broad history, repeated motivation, or unneeded narrative.

For documents, explicitly require concise writing:

```text
Keep descriptions concise and avoid filler. Prefer tables when they reduce text.
```

### 5. Set Boundaries

Every useful prompt should say what is in scope and out of scope.

Use this pattern:

```text
In scope:
- ...

Out of scope:
- ...
```

Boundary rules:

- Do not request broad architecture unless the goal requires it.
- Do not let one domain prompt drift into another platform unless explicitly requested.
- For iOS / Apple work, stay inside Apple platform, App Store, StoreKit, Apple Search Ads, and Apple ecosystem constraints unless the task names another platform.
- Do not ask for extra product modules unless validated by the source task.
- Do not ask for data repair, sync jobs, compensation jobs, or automation unless root-cause evidence proves they are necessary.
- For code, keep changes inside the smallest viable module.
- For documents, do not over-explain obvious concepts.

### 6. Prefer Reuse Before Custom Work

For coding prompts, include this rule:

```text
Before building custom code, inspect existing project components, utilities, design tokens, and dependencies. If an existing component, open-source package, or standard library can implement the requirement cleanly, use it. Only build custom logic when reuse cannot satisfy the requirement or would create more complexity.
```

Apply the reuse ladder:

1. Existing project component or helper.
2. Existing dependency already installed.
3. Mature open-source package that fits the stack.
4. Small custom implementation.
5. Larger custom abstraction only when repeated complexity justifies it.

Do not introduce a package for trivial logic.

### 7. Require Standards

Name standards only when relevant:

| Context | Standards to mention |
|---|---|
| Java backend | Alibaba Java style, readable public business methods, small private helpers, avoid deep nesting |
| iOS | Apple Human Interface Guidelines, App Store review constraints, subscription disclosure clarity |
| Web frontend | Existing design system, responsive layout, accessibility, no unnecessary custom components |
| App Store / ASO | Apple Search Ads structure, App Store metadata constraints, subscription trust |
| Documents | Markdown headings, table of contents, compact tables, clear verdict |

Use standards as constraints, not as long explanations.

### 8. Specify Output Format

Make the deliverable explicit:

```text
Output as a Markdown document with:
- H1 title.
- Table of contents.
- Numbered H2 sections.
- Tables for comparisons and metrics.
- Final verdict section.
```

For code:

```text
Implement the change, then report:
- Files changed.
- Tests run.
- Behavior verified.
- Risks or follow-up work.
```

### 9. Define Loop Stages

When the task needs iteration, name the loop and gate criteria.

Use this compact structure:

| Stage | Goal | Input | Output | Gate |
|---|---|---|---|---|
| 1. Context | Understand scope | User brief, repo/docs | Problem statement | Scope confirmed |
| 2. Draft | Produce first version | Context | Draft artifact | Covers required sections |
| 3. Review | Find gaps | Draft + criteria | Revision list | No missing must-haves |
| 4. Refine | Improve output | Revision list | Final artifact | Meets acceptance criteria |
| 5. Validate | Check execution | Tests, evidence, metrics | Verification note | Pass/fail decision |

Only include loop stages that the user actually needs.

For AI product/design loops, require explicit handoff points:

```text
Stop after the prompt artifact and wait for user-provided low-fi screens before writing PRD or implementation tasks.
```

### 10. Add Acceptance Criteria

Acceptance criteria should be observable:

```text
The output is acceptable only if:
- It answers every requested section.
- It avoids generic advice.
- It gives a clear go/no-go verdict.
- It includes first-stage validation metrics.
```

For development:

```text
The task is complete only if:
- Existing components/dependencies were checked.
- The smallest implementation was chosen.
- Tests or manual verification were run.
- The final answer lists changed files and verification status.
```

### 11. Avoid Overdesign

Remove these unless required:

- Multi-agent orchestration.
- Unneeded frameworks.
- Complex templates for a small task.
- Long persona setup.
- Generic “best practices” sections.
- Multiple output formats for one deliverable.
- Implementation plans without acceptance gates.

If the prompt is longer than the task itself, compress it.

## Prompt Template

Use this as the default structure:

```text
You are [role only if useful].

Task:
[One-sentence job.]

Context:
- [Only decision-relevant background.]
- [Constraints.]

Anchor:
- Create new anchor: [anchor-name]
- Or inherit anchor: [anchor-name]

Business / technical scope:
- Domain:
- Target platform:
- User / buyer:
- Business goal:
- Required standards:
- Validation signal:

In scope:
- [...]

Out of scope:
- [...]

Rules:
- Keep output concise and token-efficient.
- Prefer tables when they reduce prose.
- Reuse existing project components, utilities, dependencies, or mature open-source packages before custom development.
- Follow relevant standards: [Alibaba / Apple HIG / existing design system / App Store rules / project conventions].
- Do not overdesign; choose the smallest solution that satisfies the goal.

Loop stages:
1. [Stage]: [goal] -> [output] -> [gate]
2. [Stage]: [goal] -> [output] -> [gate]

Output format:
- Markdown document with title and table of contents.
- Numbered sections matching the requested deliverables.
- Tables for comparisons, metrics, and decisions.
- Final verdict.

Acceptance criteria:
- [...]
- [...]
```

## Anchor + Segment Template

Use this for prompt libraries or staged work:

```text
Prompt 0 - Anchor:
Anchor: [project-or-domain-anchor]

Fixed scope and direction:
- Domain:
- Target platform:
- User / buyer:
- Business goal:
- In scope:
- Out of scope:
- Required standards:
- Reuse rules:
- Loop / validation rules:

For all later prompts, inherit this anchor unless a prompt explicitly creates a new anchor.
```

```text
Prompt N - Segment:
Inherit anchor: [project-or-domain-anchor].

Segment task:
[Specific work for this round.]

Output:
[Expected artifact.]

Acceptance criteria:
- [...]
```

## Code Prompt Add-on

Append this when the prompt asks for implementation:

```text
Development constraints:
- Read the existing codebase first and follow local patterns.
- Check existing components, helpers, utilities, design tokens, and dependencies before writing new code.
- Use an installed package or mature open-source library when it cleanly solves the problem.
- Add custom code only when reuse is not enough.
- Keep changes in the smallest viable scope.
- Follow relevant coding standards and platform guidelines.
- Run tests or targeted verification before final response.
- Report changed files, verification commands, and remaining risks.
```

## Document Prompt Add-on

Append this when the prompt asks for a report, PRD, strategy, or research document:

```text
Document constraints:
- Output Markdown.
- Add a title and table of contents.
- Use concise descriptions to save tokens.
- Prefer tables for structured comparisons.
- Separate facts, assumptions, and recommendations.
- End with a clear verdict and next action.
```

## Quality Check

Before returning a prompt, verify:

- The task can be executed without extra interpretation.
- The scope is narrow enough.
- Multi-step prompts use an anchor instead of repeating the full fixed context.
- The output format is explicit.
- Reuse rules are included for coding tasks.
- Standards are named only when relevant.
- Loop stages exist only when useful and include gates.
- Acceptance criteria are measurable.
- The prompt avoids filler and repeated context.
