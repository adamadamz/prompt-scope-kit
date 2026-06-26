# Top 3 Skill Breakdown

> Project: `prompt-scope-kit`  
> Naming rule: use `xxx-skill` for every public skill folder and `name` field.

## Table of Contents

1. [Naming Rule](#1-naming-rule)
2. [Top 3 Skills](#2-top-3-skills)
3. [Skill 1: prompt-writer-skill](#3-skill-1-prompt-writer-skill)
4. [Skill 2: ios-apple-skill](#4-skill-2-ios-apple-skill)
5. [Skill 3: wechat-mini-program-skill](#5-skill-3-wechat-mini-program-skill)
6. [Boundary Rules](#6-boundary-rules)
7. [Build Order](#7-build-order)

## 1. Naming Rule

All public skills should use this shape:

```text
xxx-skill
```

Examples:

| Good | Avoid |
|---|---|
| `prompt-writer-skill` | `prompt-writer` |
| `ios-apple-skill` | `ios-apple` |
| `wechat-mini-program-skill` | `mini-program` |
| `wechat-mini-game-skill` | `game-skill` |

Rules:

- Keep names lowercase.
- Use hyphens only.
- End with `-skill`.
- Use platform or business domain before `-skill`.
- Do not mix multiple ecosystems in one skill name.

## 2. Top 3 Skills

| Rank | Skill | Purpose | Status | Why top 3 |
|---:|---|---|---|---|
| 1 | `prompt-writer-skill` | Core prompt framework: scope, reuse, standards, loop gates | Built | It is the foundation for every other business prompt |
| 2 | `ios-apple-skill` | iOS app, Apple ecosystem, App Store, ASA, StoreKit, subscriptions | Next | This is the current main business direction |
| 3 | `wechat-mini-program-skill` | WeChat Mini Program product, development, release, growth constraints | Next after iOS | It is a distinct platform with strong rules and should not be mixed with iOS |

## 3. Skill 1: prompt-writer-skill

### 3.1 Positioning

`prompt-writer-skill` is the root skill. It does not deeply implement one business platform. It teaches the agent how to write compact, executable prompts with business scope, technical boundaries, reuse rules, standards, loop stages, and acceptance criteria.

### 3.2 Trigger Scenarios

| Trigger | Example |
|---|---|
| Write a prompt | "Write a prompt for an iOS market report" |
| Refine a prompt | "Make this prompt more executable" |
| Split a prompt | "Break this into stages" |
| Build a prompt library | "Add a new scope for WeChat Mini Programs" |
| Add loop gates | "Define each iteration stage clearly" |

### 3.3 In Scope

| Area | Scope |
|---|---|
| Prompt structure | Task, context, business scope, in scope, out of scope, rules, output format |
| Anchor prompts | Fixed first prompt for scope and direction, inherited by later segment prompts |
| Token control | Concise context, tables, no filler |
| Reuse policy | Existing components, installed deps, native APIs, mature packages first |
| Standards | Apple, Alibaba, App Store, project conventions when relevant |
| Loop setup | Stage, goal, output, gate |

### 3.4 Out of Scope

| Area | Boundary |
|---|---|
| Deep iOS implementation | Delegate to `ios-apple-skill` |
| WeChat-specific release rules | Delegate to future WeChat skills |
| Long platform manuals | Keep in platform-specific references |
| Generic prompt theory | Avoid; focus on executable prompts |

### 3.5 File Shape

```text
skills/prompt-writer-skill/
├── SKILL.md
└── references/
    └── ios-apple-ecosystem.md
```

Later, move iOS details into `ios-apple-skill` once that skill is created.

## 4. Skill 2: ios-apple-skill

### 4.1 Positioning

`ios-apple-skill` should specialize in native iOS and Apple ecosystem prompts. It should cover product strategy, App Store growth, Apple Search Ads, subscriptions, StoreKit, SwiftUI implementation, widgets, notifications, privacy, review readiness, and validation.

### 4.2 Trigger Scenarios

| Trigger | Example |
|---|---|
| iOS app product strategy | "Create an iOS subscription app validation plan" |
| SwiftUI implementation prompt | "Write a prompt to implement onboarding in SwiftUI" |
| StoreKit / subscription | "Define subscription paywall and restore purchase requirements" |
| App Store / ASO | "Create CPP and ASA keyword testing prompts" |
| Widget / notification | "Write a prompt for Lock Screen widget and prayer reminders" |

### 4.3 In Scope

| Area | Scope |
|---|---|
| Native app | Swift, SwiftUI, UIKit when needed |
| Apple frameworks | StoreKit, WidgetKit, App Intents, Notifications, iCloud when relevant |
| Growth | ASO, Apple Search Ads, Custom Product Pages, Product Page Optimization |
| Monetization | Trials, subscriptions, entitlements, restore purchase, paywall trust |
| Compliance | Apple HIG, App Store Review Guidelines, privacy, ATT when relevant |
| Validation | Simulator/device checks, StoreKit tests, event tracking, review-risk check |

### 4.4 Out of Scope

| Area | Boundary |
|---|---|
| Android | Separate future skill |
| WeChat | Separate WeChat skills |
| Web dashboard | Only if explicitly required |
| Heavy backend | Keep minimal unless required by feature |
| Broad community systems | Avoid unless validated by product hypothesis |

### 4.5 Suggested File Shape

```text
skills/ios-apple-skill/
├── SKILL.md
└── references/
    ├── app-store-growth.md
    ├── storekit-subscriptions.md
    └── swiftui-development.md
```

Keep `SKILL.md` short. Put detailed App Store, StoreKit, and SwiftUI rules into references.

### 4.6 Loop Presets

| Loop | Stages |
|---|---|
| Product validation | Segment -> Store demand -> Onboarding -> Paywall -> Retention |
| iOS development | Inspect -> Implement -> Verify -> Review Apple risk -> Report |
| App Store growth | Keyword map -> CPP -> ASA test -> Trial signal -> Metadata iteration |

## 5. Skill 3: wechat-mini-program-skill

### 5.1 Positioning

`wechat-mini-program-skill` should specialize in WeChat Mini Program product and development prompts. It should not be a generic WeChat skill and should not include Mini Game rules unless explicitly needed.

### 5.2 Trigger Scenarios

| Trigger | Example |
|---|---|
| Mini Program product scope | "Write a prompt for a WeChat Mini Program MVP" |
| Mini Program implementation | "Create a development prompt for pages, components, and cloud functions" |
| WeChat release readiness | "Define Mini Program review and permission checks" |
| Growth inside WeChat | "Design sharing, group entry, QR code, and retention loop prompts" |

### 5.3 In Scope

| Area | Scope |
|---|---|
| Mini Program app | Pages, components, routing, state, storage |
| WeChat platform | Login, user profile permissions, sharing, QR codes, subscriptions/messages when relevant |
| Cloud / backend | WeChat CloudBase or existing backend, only when needed |
| Review | Mini Program category, content compliance, permission explanation |
| Growth | Group sharing, QR code entry, official account handoff, retention loops |
| Validation | DevTools preview, real-device check, review-risk checklist |

### 5.4 Out of Scope

| Area | Boundary |
|---|---|
| iOS native | Use `ios-apple-skill` |
| WeChat Mini Game | Use `wechat-mini-game-skill` later |
| Official Account article ops | Use a future `wechat-ecosystem-skill` if needed |
| Full custom backend | Avoid unless existing APIs are insufficient |
| Complex game loop | Mini Game-specific, not Mini Program |

### 5.5 Suggested File Shape

```text
skills/wechat-mini-program-skill/
├── SKILL.md
└── references/
    ├── mini-program-development.md
    ├── wechat-review-compliance.md
    └── wechat-growth-loops.md
```

### 5.6 Loop Presets

| Loop | Stages |
|---|---|
| Product validation | Scenario -> Entry path -> Core page -> Share loop -> Retention signal |
| Development | Inspect -> Reuse components -> Implement page/API -> DevTools preview -> Real-device check |
| Review readiness | Category -> Permissions -> Content compliance -> Test account -> Submission notes |

## 6. Boundary Rules

| Rule | Why |
|---|---|
| One skill owns one ecosystem | Prevents iOS, WeChat, web, and backend rules from mixing |
| Put details in references | Keeps `SKILL.md` short and token-efficient |
| Keep code reuse mandatory | Avoids rebuilding components, packages, or native platform features |
| Use anchor prompts for repeated scope | Avoids copying the same total prompt into every segment |
| Add loop gates only when needed | Prevents over-designed prompts |
| Name every public skill with `-skill` | Keeps command usage predictable |

## 7. Build Order

| Step | Action | Output |
|---:|---|---|
| 1 | Rename current core skill | `prompt-writer-skill` |
| 2 | Extract iOS reference into its own skill | `ios-apple-skill` |
| 3 | Add WeChat Mini Program skill | `wechat-mini-program-skill` |
| 4 | Add WeChat Mini Game skill | `wechat-mini-game-skill` |
| 5 | Add broader WeChat ecosystem skill only if needed | `wechat-ecosystem-skill` |
