# {{App name}} Motion Language

Version {{1.0}} · Owner: {{design-system owner}} · Last updated {{date}}

**Personality:** {{Precise | Calm | Friendly | Expressive}} · **Intensity:** {{Subtle | Balanced | Rich}} · **Haptics:** {{Off | Key moments | Rich}} · **Celebrations:** {{Never | Milestones only | Often}}

**Why this personality:** {{2–3 sentences citing the signals: category, audience, tone, user preference.}}

## 1. Principles

1. **Every touch answers within 100 ms.** Press state on touch-down. If the result takes longer, the control shows it is working.
2. **One meaning, one motion.** Success, error, loading and undo look the same on every screen. New screens reuse patterns; they don't invent them.
3. **Motion explains, never decorates.** Movement shows where something came from, where it went, or what changed.
4. **{{Confidence over celebration | Calm over busy | Warm, not loud | Reward real progress}}.** {{One sentence tuned to the personality.}}
5. **Tokens, not numbers.** No raw durations, curves or haptic calls in feature code.

## 2. Tokens

### Timing and easing

| Token | Value | Use for |
|---|---|---|
| `duration.instant` | {{}} | Press states, ticks, color changes |
| `duration.quick` | {{}} | Fades, toggles, exits |
| `duration.base` | {{}} | Default: toasts, list changes, content swap |
| `duration.slow` | {{}} | Sheets, modals, page pushes, success mark |
| `duration.deliberate` | {{}} | Number roll-ups, milestones |
| `ease.standard` | {{}} | Movement within the screen |
| `ease.enter` | {{}} | Things arriving |
| `ease.exit` | {{}} | Things leaving (≈30% shorter) |
| `spring` | {{damping / response}} | Toggles, success mark, drag release |

### Other

| Token | Value | Rule |
|---|---|---|
| `scale.press` | {{button / card}} | Every tappable surface |
| `distance.nudge` | {{}} | Content fading in rises this far |
| `stagger.list` | {{ms, max items}} | First load of lists only |
| `delay.loader` / `minimum.loader` | {{}} | No loader before delay; once shown, keep it the minimum |
| `toast.duration` | {{normal / with Undo}} | Timer pauses while touched |

### Haptics

| Token | iOS | Android | Fires on (in this app) |
|---|---|---|---|
| `haptic.select` | Selection | CLOCK_TICK | {{}} |
| `haptic.light` | Impact light{{/soft}} | KEYBOARD_TAP | {{}} |
| `haptic.success` | Notification success | CONFIRM | {{e.g. payment sent, booking confirmed}} |
| `haptic.warning` | Notification warning | LONG_PRESS | Destructive confirm opened |
| `haptic.error` | Notification error | REJECT | Failed submit |

Max one haptic per user action. None on scroll or passive updates.

### Reduced motion

{{Describe: movement replaced by fades of duration.quick, no shimmer, numbers update without roll, springs become standard curves.}}

## 3. Patterns

For each pattern: rule, tokens, haptic, where it appears in **this** app, and what is forbidden.

1. **Press** — {{}}
2. **Toggle with consequence** — {{}}
3. **Async button** — {{}}
4. **Skeleton then content** — {{}}
5. **Number change** — {{}}
6. **Inline validation** — {{}}
7. **Toast with Undo** — {{}}
8. **Confirm sheet** — {{}}
9. **Success moment** — {{}}
10. **Status tracker** — {{}}

Navigation uses platform transitions only. {{List any approved shared-element transitions.}}

## 4. Which pattern, when

| When the user… (real actions in this app) | Use | Never |
|---|---|---|
| {{Taps "Send"}} | 3 → 9 → 10 | Full-screen spinner |
| {{}} | {{}} | {{}} |

## 5. Celebrations

{{Policy. If "Milestones only", list each milestone explicitly.}}

## 6. Governance

- Owner: {{}}. New patterns need owner approval.
- Patterns ship as shared components: {{component names and paths}}.
- Tokens live in: {{file paths}}.
- Lint: {{rule}} blocks raw durations, curves and haptic calls outside token files.
- Figma: library uses the same token and pattern names.

## 7. Screen review checklist

- [ ] All tappables use the shared Press behavior
- [ ] No raw durations or curves in feature code
- [ ] Remote data loads with a layout-shaped skeleton
- [ ] Every disabled button says why
- [ ] Field errors name the problem and the fix
- [ ] Reversible actions use toast + Undo
- [ ] Destructive color only on destructive confirm buttons
- [ ] At most one haptic per action
- [ ] Success states real values plus one next step
- [ ] Long processes use the Status tracker
- [ ] Reduced motion tested
- [ ] Screen recording compared against this document
