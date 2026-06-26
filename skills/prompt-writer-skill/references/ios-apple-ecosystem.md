# iOS / Apple Ecosystem Prompt Scope

Use this reference when writing prompts for iOS app development, Apple ecosystem products, App Store growth, subscriptions, ASO, Apple Search Ads, Swift, SwiftUI, StoreKit, widgets, notifications, or Apple review readiness.

## Contents

1. [Scope](#1-scope)
2. [Out of Scope Unless Requested](#2-out-of-scope-unless-requested)
3. [Business Direction](#3-business-direction)
4. [Prompt Rules](#4-prompt-rules)
5. [Development Boundaries](#5-development-boundaries)
6. [Loop Presets](#6-loop-presets)
7. [iOS Prompt Add-on](#7-ios-prompt-add-on)

## 1. Scope

| Area | In scope |
|---|---|
| App development | Native iOS, Swift, SwiftUI, UIKit when needed, Xcode project work |
| Apple ecosystem | WidgetKit, App Intents, Shortcuts, Siri, Live Activities, Push Notifications, iCloud, HealthKit, watchOS companion only when relevant |
| Monetization | StoreKit, subscriptions, trials, paywall copy, entitlement states, restore purchase, subscription disclosure |
| Growth | App Store metadata, ASO, Custom Product Pages, Product Page Optimization, Apple Search Ads, review strategy |
| Compliance | Apple Human Interface Guidelines, App Store Review Guidelines, privacy nutrition labels, ATT when relevant |
| Quality | Accessibility, localization, analytics events, crash-free operation, performance, review-ready behavior |

## 2. Out of Scope Unless Requested

| Area | Boundary |
|---|---|
| Android | Do not include unless the user asks for cross-platform |
| Web app | Do not add web dashboards or landing pages unless needed for validation |
| WeChat / mini programs / mini games | Keep out of iOS prompts; define in separate domain references later |
| Backend platform buildout | Keep minimal; use existing backend or simple service assumptions unless the feature requires backend work |
| Social/community systems | Avoid unless the product hypothesis explicitly depends on it |
| Complex AI pipelines | Avoid unless they are the product core and privacy/review risk is addressed |

## 3. Business Direction

For indie iOS prompts, prefer market-first and narrow-scope execution:

- Start with one user segment, one job-to-be-done, and one paid signal.
- Prefer App Store searchable demand over broad brand positioning.
- Tie product scope to trial, retention, or paid conversion.
- Avoid building a platform before validating willingness to pay.
- Treat subscription trust as a product requirement, not only a paywall design.
- Define whether the current loop is research, ASO, onboarding, paywall, implementation, or release readiness.

## 4. Prompt Rules

Add these rules to iOS / Apple prompts when relevant:

```text
Apple ecosystem rules:
- Stay within native iOS and Apple ecosystem scope unless another platform is explicitly requested.
- Follow Apple Human Interface Guidelines, App Store Review Guidelines, and StoreKit subscription disclosure expectations.
- Prefer SwiftUI and native Apple frameworks unless the existing project uses another pattern.
- Reuse existing components, view models, services, assets, packages, and design tokens before creating new ones.
- Use StoreKit-native purchase, restore, entitlement, trial, and subscription-state patterns.
- Do not use dark patterns in paywalls, trials, notifications, or review prompts.
- Keep privacy-sensitive features explicit, permission-based, and review-safe.
- Verify current Apple rules or APIs from official Apple sources before making release-critical claims.
```

## 5. Development Boundaries

| Topic | Rule |
|---|---|
| UI | Prefer SwiftUI, existing components, system controls, Dynamic Type, VoiceOver, safe areas |
| State | Follow the project's existing architecture before introducing a new one |
| Packages | Use installed packages first; add a mature package only when native APIs or existing code are insufficient |
| StoreKit | Cover purchase, trial, restore, entitlement refresh, expired state, billing retry, cancellation messaging |
| Notifications | Ask permission only after value is clear; include off/modify controls |
| Widgets | Keep timelines efficient; do not require unnecessary network work in widget extension |
| Privacy | Minimize data collection; state what is stored locally, synced, or sent to servers |
| Localization | Include target locales and App Store metadata implications when growth work crosses countries |
| Testing | Require simulator/device checks, StoreKit testing, snapshot or manual UI checks as appropriate |

## 6. Loop Presets

### Product Validation Loop

| Stage | Goal | Output | Gate |
|---|---|---|---|
| 1. Segment | Pick narrow user and scenario | User segment + use case | One clear paid pain |
| 2. Store demand | Map keywords and competitors | ASO / ASA keyword set | Search intent exists |
| 3. Onboarding | Convert intent to setup | Onboarding script | User reaches aha moment |
| 4. Paywall | Test willingness to pay | Offer + trial hypothesis | Install to trial target |
| 5. Retention | Prove habit | D1/D7 events | Retention threshold met |

### iOS Development Loop

| Stage | Goal | Output | Gate |
|---|---|---|---|
| 1. Inspect | Read project patterns | Implementation notes | Reuse path chosen |
| 2. Implement | Smallest viable change | Code changes | Scope unchanged |
| 3. Verify | Run targeted checks | Test/manual evidence | No obvious regression |
| 4. Review | Check Apple/platform risk | Risk note | Review-safe behavior |
| 5. Report | Summarize outcome | Files + verification | User can continue |

## 7. iOS Prompt Add-on

Append this block to iOS prompts:

```text
iOS / Apple constraints:
- Target native iOS and Apple ecosystem only.
- Follow Apple HIG, App Store Review Guidelines, StoreKit rules, and project conventions.
- Use SwiftUI/native Apple frameworks unless the existing project dictates otherwise.
- Reuse existing project code and installed dependencies before custom implementation.
- Keep implementation minimal and review-safe.
- Define permission, privacy, subscription, and restore-purchase behavior when relevant.
- Include validation steps: simulator/device, StoreKit test, UI check, analytics event, or App Store metadata review as appropriate.
```
