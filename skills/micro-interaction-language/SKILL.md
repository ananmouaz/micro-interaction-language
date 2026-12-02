---
name: micro-interaction-language
description: Define one micro-interaction language (motion, feedback, haptics, loading, confirmation and success patterns) that every screen of an app follows, then write it into the codebase as a spec plus token files. Either interviews the user about their preferences or inspects the app and proposes a fitting style itself. Use when the user asks for a motion system, micro-interaction guidelines, animation tokens, haptics rules, "make the app feel polished / enterprise / like Revolut", "make interactions consistent across pages", or wants to audit inconsistent animations. Works for iOS (SwiftUI/UIKit), Android (Compose), React Native, Flutter and web.
---

# Micro-Interaction Language

Goal: every screen in the app answers taps, loads data, validates input, confirms, succeeds and fails **the same way**. Polished apps (Revolut, Wise, Monzo, Cash App, Slack) don't use more animation than others. They use about ten patterns, each with one fixed timing, curve and haptic, repeated everywhere.

The output of this skill is:

1. `MOTION_LANGUAGE.md` at the repo root (or `docs/`): the spec the whole team follows.
2. Token files for each platform found in the repo (durations, easings, press scale, haptics).
3. `MOTION_AUDIT.md`: where the current code breaks the new language, ranked by traffic.
4. Optionally: shared components (AsyncButton, Toast, Skeleton, StatusTracker...) and a lint rule.

## Step 0: Read the references you need

- `references/research.md`: what top apps do today, with Mobbin links. Use it to justify choices.
- `references/personalities.md`: the 4 motion personalities with full token values, and how to pick one.
- `references/patterns.md`: the 10 core patterns. Each one has a rule, tokens, haptic, and "never".
- `references/platforms.md`: token and haptic code for SwiftUI, UIKit, Compose, React Native, Flutter, CSS.
- `references/audit.md`: search patterns to find animation and feedback code in each stack.
- `templates/MOTION_LANGUAGE.template.md`: the document to fill in.

Load `personalities.md` and `patterns.md` always. Load the others when you reach the step that needs them.

## Step 1: Inspect the app (always, before asking anything)

Spend a few tool calls, not a long crawl. Find:

| Signal | Where to look |
|---|---|
| Platform(s) and UI stack | `Package.swift`, `*.xcodeproj`, `build.gradle(.kts)`, `package.json` (react-native, expo, next, vite), `pubspec.yaml` |
| Product category and audience | README, app name, App Store / Play copy, onboarding strings, domain words in models (`Transfer`, `Workout`, `Order`, `Patient`) |
| Existing design system | `theme`, `tokens`, `DesignSystem`, `colors`, Tailwind config, `Theme.kt`, `Color+...swift` |
| Existing motion | durations, curves, springs, `withAnimation`, `animate*AsState`, `Animated`, `reanimated`, `framer-motion`, `transition:` (see `references/audit.md`) |
| Existing feedback | toasts/snackbars, alerts, spinners, skeletons, haptic calls |
| Brand tone | brand colors, font choice, copy voice (formal vs playful), illustration style |

If there is no code (a fresh idea or a design-only project), ask for a one-line description of the app and its audience instead.

Write down a short "app profile" for yourself: category, audience, regulated or not, tone, platforms, current motion state (none / scattered / partial system).

## Step 2: Choose a mode

Ask the user once, with the question tool if available (`AskUserQuestion`), otherwise as a short numbered question:

> How do you want to define the interaction language?
> 1. **Suggest one for me**: I'll pick a style from what I found in the app and explain why.
> 2. **Ask me my preferences**: about 6 quick questions.

If the user already said which they want, or said "just do it", skip the question and use **Suggest**.

### Mode A: Suggest

1. Score the app profile against the selection table in `references/personalities.md` and pick one personality: **Precise**, **Calm**, **Friendly** or **Expressive**.
2. Pick the intensity (subtle / balanced / rich), haptic level and celebration policy that the table recommends.
3. Present the proposal in 5 to 8 lines: personality, why (cite 2 to 3 concrete signals you found, like "money transfers + formal copy + navy palette"), the 3 most visible consequences (e.g. "buttons show their own progress, no confetti, success haptic only when money moves"), and the reference apps it resembles.
4. Ask for a yes or one change. Don't start a second interview.

### Mode B: Ask preferences

Ask these, in at most two rounds, offering a recommended default (from Step 1) for each:

1. **Personality**: Precise (fintech, B2B, trust) · Calm (health, productivity, wellbeing) · Friendly (consumer, marketplace, social) · Expressive (games, kids, fitness streaks)
2. **Intensity**: Subtle · Balanced · Rich
3. **Haptics**: Off · Key moments only · Rich
4. **Celebrations** (confetti, big success screens): Never · Milestones only · Often
5. **Platforms** to generate tokens for (prefill with what you detected)
6. **An app they admire** for feel (optional). Map it to the closest personality using `references/research.md`.

Then apply the answers to the personality's base tokens using the intensity modifiers in `references/personalities.md`.

## Step 3: Write the language

Fill `templates/MOTION_LANGUAGE.template.md` and save it as `MOTION_LANGUAGE.md` (respect an existing `docs/` folder). Rules:

- Use the exact token values of the chosen personality after modifiers. Every value in the doc must come from the token table; no one-off numbers.
- Include all 10 patterns from `references/patterns.md`. Adapt each pattern's wording to the app's domain (a fitness app's "status tracker" is a workout upload or plan generation; an e-commerce app's is order delivery).
- Fill the "When the user… → use pattern" mapping table with the app's **real** screens and actions found in Step 1.
- Keep the 5 principles; you may rephrase them for the domain but not drop any.
- State what is forbidden (custom durations, ad-hoc toasts, raw haptic calls, red outside destructive actions).

## Step 4: Write tokens into the codebase

Using `references/platforms.md`, create token files that match the project's conventions (folder, naming, language). Typical locations:

- SwiftUI/UIKit: `DesignSystem/Motion.swift`, `DesignSystem/Haptics.swift`
- Compose: `ui/theme/Motion.kt`, `ui/theme/Haptics.kt`
- React Native: `src/theme/motion.ts`, `src/theme/haptics.ts`
- Flutter: `lib/theme/motion.dart`
- Web: `src/styles/motion.css` (CSS custom properties) plus `motion.ts` if the app animates in JS

If a design system already exists, add to it instead of creating a parallel one. Always include the reduced-motion fallback.

## Step 5: Audit

Run the searches in `references/audit.md`. Write `MOTION_AUDIT.md` with a table: file and line, what it does now, which pattern it should use, effort (S/M/L). Order by likely traffic (home, main action flow, onboarding, settings). Count totals at the top.

## Step 6: Offer the next step

End by telling the user what was written (paths) and offering, without doing it unasked:

- Build the shared components for the top 4 patterns (Press, Async button, Skeleton, Toast).
- Migrate the top flow from the audit.
- Add a lint rule that flags raw durations, custom curves and direct haptic calls outside the token files.
- Generate an HTML playground of the language (see `examples/precise-fintech-playbook.html` for the shape).

## Guardrails

- Never change product behavior while writing the language. Steps 3 to 5 only add docs and token files.
- Respect platform conventions: iOS sheets and navigation pushes use system transitions; don't replace them with custom ones.
- Always honor reduced motion (iOS Reduce Motion, Android animator scale 0, `prefers-reduced-motion`): replace movement with short fades, keep state changes visible.
- One haptic per user action at most. No haptics on scroll or passive updates.
- Don't copy another company's brand assets. Reference apps describe a feel, not a look to clone.
