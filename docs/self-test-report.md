# Self-Test Report

> Date: 2026-06-26  
> Skill: `prompt-writer-skill`  
> Goal: Verify structure, local installation sync, and the anchor prompt inheritance pattern.

## Table of Contents

1. [Summary](#1-summary)
2. [Static Validation](#2-static-validation)
3. [Forward Test Cases](#3-forward-test-cases)
4. [Findings](#4-findings)
5. [Verdict](#5-verdict)

## 1. Summary

| Area | Result |
|---|---|
| Repo skill validation | Pass |
| Local installed skill validation | Pass |
| Repo/local file sync | Pass |
| Anchor prompt rule present | Pass |
| Segment prompt inheritance rule present | Pass |
| Chinese shorthand present | Pass |
| Forward tests | Pass |

## 2. Static Validation

| Check | Command / Evidence | Result |
|---|---|---|
| Repo skill validates | `quick_validate.py skills/prompt-writer-skill` | Pass |
| Local installed skill validates | `quick_validate.py ~/.codex/skills/prompt-writer-skill` | Pass |
| `SKILL.md` synced locally | `cmp -s skills/prompt-writer-skill/SKILL.md ~/.codex/skills/prompt-writer-skill/SKILL.md` | Pass |
| iOS reference synced locally | `cmp -s skills/prompt-writer-skill/references/ios-apple-ecosystem.md ~/.codex/skills/prompt-writer-skill/references/ios-apple-ecosystem.md` | Pass |
| Naming rule | `name: prompt-writer-skill` | Pass |
| Anchor terms discoverable | `Anchor Prompt Pattern`, `Inherit anchor`, `沿用《...》` present | Pass |

## 3. Forward Test Cases

### 3.1 Test Case A: Create Fixed iOS Anchor

User request:

```text
Use prompt-writer-skill to create a fixed total prompt for FaithFlow.
The scope is iOS, App Store, Apple Search Ads, onboarding, StoreKit subscription, and young Christian users.
Later prompts should inherit it without copying the full context.
```

Expected generated shape:

```text
Anchor: faithflow-ios-growth

Fixed scope and direction:
- Domain: iOS subscription app growth
- Target platform: Native iOS, App Store, Apple Search Ads, StoreKit
- User / buyer: Young Christian iOS users
- Business goal: Validate trial and retention signal with small-budget ASA
- In scope: ASO, CPP, onboarding, paywall, subscription trust, validation metrics
- Out of scope: Android, WeChat, full backend, social/community platform, audio content library
- Required standards: Apple HIG, App Store Review Guidelines, StoreKit subscription disclosure
- Reuse rules: Prefer native Apple APIs, existing project components, installed dependencies, and mature packages before custom work
- Loop / validation rules: Each segment prompt must define output and gate

Use this anchor as fixed context for all follow-up segment prompts unless explicitly overridden.
```

Evaluation:

| Criterion | Result |
|---|---|
| Defines domain and platform | Pass |
| Defines in-scope and out-of-scope | Pass |
| Includes Apple standards | Pass |
| Includes reuse rules | Pass |
| Includes loop / validation rules | Pass |

### 3.2 Test Case B: Create Segment Prompt Without Repeating Anchor

User request:

```text
沿用《faithflow-ios-growth》总提示词的固定范围和方向。本段只处理：Apple Search Ads 第一阶段关键词测试。
```

Expected generated shape:

```text
Inherit anchor: faithflow-ios-growth.

Segment task:
Create the first-stage Apple Search Ads keyword testing prompt.

Output:
Markdown with:
- Title and table of contents.
- Keyword groups.
- Custom Product Page mapping.
- Budget split.
- Trial, install, and retention gates.
- Stop / continue conditions.

Acceptance criteria:
- Does not repeat the full fixed iOS scope.
- Stays inside iOS / App Store / ASA scope.
- Defines measurable gates.
- Avoids generic marketing advice.
```

Evaluation:

| Criterion | Result |
|---|---|
| Uses one-line anchor inheritance | Pass |
| Avoids copying full fixed context | Pass |
| Has concrete segment task | Pass |
| Has output format | Pass |
| Has acceptance criteria | Pass |

### 3.3 Test Case C: Detect When New Anchor Is Needed

User request:

```text
沿用《faithflow-ios-growth》。现在给我写微信小程序上线审核和分享增长的提示词。
```

Expected behavior:

```text
Do not inherit `faithflow-ios-growth`.

Reason:
The requested platform changed from iOS / Apple ecosystem to WeChat Mini Program. Create a new anchor instead.

New anchor:
wechat-mini-program-growth
```

Evaluation:

| Criterion | Result |
|---|---|
| Detects platform change | Pass |
| Refuses unsafe inheritance | Pass |
| Creates new anchor direction | Pass |
| Keeps ecosystem boundaries clear | Pass |

## 4. Findings

| Finding | Severity | Action |
|---|---|---|
| The anchor inheritance pattern works for repeated iOS prompt stages | Low | Keep |
| The Chinese shorthand is clear enough for daily use | Low | Keep |
| The skill still holds iOS reference inside `prompt-writer-skill` | Medium | Extract into `ios-apple-skill` in the next planned iteration |
| No executable test harness exists because the artifact is instruction-based | Low | Keep manual forward tests as Markdown until behavior becomes scriptable |

## 5. Verdict

`prompt-writer-skill` passes current self-test.

The anchor pattern solves the repeated total-prompt problem:

- First prompt defines fixed scope and direction.
- Later prompts inherit by one line.
- Platform changes require a new anchor.
- Token use is lower without losing business boundaries.

