---
name: ios-design-stack
description: >
  Front door for designing an iOS screen or polishing one that exists. Runs six steps
  (think, rules, patterns, tokens, build, grade) and loads the one best skill for each,
  instead of repeating them. Use for "design a [screen]", "make this view look native",
  "is this HIG-correct", or before shipping any user-facing SwiftUI change.
user-invocable: true
argument-hint: "Design a [screen] for [app]"
---

# /ios-design-stack

This skill holds the order, not the content. Each step names the skill that does it
best. Load that skill when you reach the step, not before. In the ios-skills-collection
plugin every name below is `skills/<name>/SKILL.md`; in this repo the three
`jordancoin--` skills live under `skills/` without the prefix.

Treat the brief as the design brief. If a screen already exists, step 6 comes first:
grade what is there, then redesign only what fails.

## 1. Think: one feeling, one focal point

Load `jordancoin--design-philosophy`. Write down, before any layout:
- the one word this screen should feel like
- the one thing the eye lands on first
- the one primary action, placed in the bottom third (thumb zone)
- what you will leave out

For product-type conventions (finance, fitness, social), read the
`references/industry-conventions.md` in `ceorkm--mobile-app-ui-design`.

## 2. Rules: what Apple actually says

Ground every component choice in the HIG, not memory.
- `apple-hig` if it is installed (a local crawl of every HIG page), otherwise
  `kimsungwhee--apple-docs-mcp` to search Apple's docs.
- Xcode 27's own skills, `swiftui-whats-new-27` and `swiftui-specialist`: install them
  with `/plugin marketplace add artemnovichkov/xcode-skills`. They are Apple's text, so
  this collection links them and does not copy them.

Name the HIG page behind each choice (sheet vs. full-screen cover, list style, toolbar
placement). "It looks right" is not a reason.

## 3. Patterns: the native way to build it

| Need | Skill |
|---|---|
| Screen archetypes (settings, detail, onboarding, empty state) | `dimillian--swiftui-ui-patterns` |
| Layout, stacks, grids, lists | `dpearson2699--swiftui-layout-components` |
| Navigation, sheets, tabs | `dpearson2699--swiftui-navigation` |
| iOS 26+ Liquid Glass | `dpearson2699--swiftui-liquid-glass` |
| Motion | `dpearson2699--swiftui-animation` |
| Visual principles in SwiftUI terms | `arjitj2--swiftui-design-principles` |
| A ready component (chart, shimmer, auth, camera) | ShipSwift's `add-component`, if installed (`npx skills add signerlabs/shipswift-skills`; it needs its MCP server or a clone of the ShipSwift repo) |
| Button labels, empty-state copy, errors | `andrewgleave--writing-for-interfaces` |

Prefer the system control. Borrow a ShipSwift component only when no system control
covers it.

## 4. Tokens and icons

Load `jordancoin--ios-design-tokens`: SF Pro type styles (never fixed point sizes),
semantic colors, 8pt spacing, continuous corners, 44pt touch targets, safe areas.
If the app has its own token file, it wins; use the app's tokens, not new ones.
Icons are SF Symbols (`sf-symbols` skill if installed, to search and verify names).

Optional canvas: to sketch in Pencil before code, follow `jordancoin--pencil-ios-design`.
Skip it when the screen is a variation of an existing one; design in SwiftUI previews.

## 5. Build

- `twostraws--swiftui-pro` for the SwiftUI itself.
- Give each screen previews for light, dark, and the largest accessibility text size.
- Build and run with `getsentry--xcodebuildmcp`; capture previews with
  `iron-ham--xcode-preview-capture`.

## 6. Grade

Run each check on screenshots or captured previews, never on the code alone:

1. **HIG**: `hig-audit` if installed (simulator walk: light, dark, largest text, VoiceOver
   labels); otherwise compare each screenshot against the step 2 pages.
2. **Accessibility**: `rgmez--swiftui-accessibility-auditor` on the view code, then
   `dadederk--ios-accessibility` for VoiceOver order, Dynamic Type and contrast.
   Xcode 27's `accessibility-dynamic-type-specialist` and
   `accessibility-sufficient-contrast-specialist` go deeper when installed.
3. **Motion**: `edwardsanchez--motioneyes-visual-analysis` if the screen animates.
4. **Taste**: back to step 1. Does the one focal point win the squint test? What can
   still go? Would Apple ship it?

Any failure sends you back to the step that owns it: a wrong control to 2, cramped
spacing to 4, a confused hierarchy to 1.

## Done

```
SCREEN: [name]   FEELING: [one word]   FOCAL POINT: [element]
HIG pages: [list]
Checks: HIG ✓  Accessibility ✓  Motion ✓/n.a.  Taste ✓
Previews: light, dark, AX5 (paths)
Files: [.swift paths]
```

For unattended iteration, wrap it: `/ralph-loop "Run /ios-design-stack: [brief].
Output <promise>DESIGN_COMPLETE</promise> when every step 6 check passes."
--max-iterations 10`.
