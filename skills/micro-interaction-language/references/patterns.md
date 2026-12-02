# The 10 core patterns

Every interaction in the app maps to one of these. Token names refer to `personalities.md`. Each pattern should ship as one shared component or modifier.

## 1. Press

- Scale to `scale.press` on touch-down over `duration.instant` with `ease.standard`. Release with `spring`.
- Applies to every tappable surface: buttons, cards, list rows (rows may use a background tint instead of scale).
- Toggled tiles keep a filled, tinted state ("Freeze card" when frozen), not just a flash.
- Haptic: none.
- Never: ripples on iOS, glows, shadows growing on press, per-screen custom scales.

## 2. Toggle with consequence

- Switch moves with `spring` over `duration.base`.
- The thing it controls changes in the same frame (card greys out, section expands, label updates).
- Optimistic: flip immediately; if the server refuses, roll back and show an error toast (pattern 7 style, no Undo).
- Haptic: light (soft for Calm).
- Never: a separate Save button for a single toggle.

## 3. Async button

- The button that started the work shows the progress. Lock its width, crossfade label to spinner after `delay.loader`.
- Once shown, keep the spinner at least `minimum.loader`.
- Success: button turns to success color with a drawn check for ~1 s, then continue (navigate or reset).
- Failure: button returns to idle, error shown inline or as a toast, error haptic.
- Disabled buttons always explain why in helper text near them ("Enter an amount to continue").
- Never: full-screen blocking spinner for actions under ~3 s; double-submits.

## 4. Loading: skeleton then content

- Skeletons copy the exact shape of the content (avatar circles, two text lines, amount on the right).
- One shimmer for the whole app: left to right, ~1.4 s loop, low contrast. Calm may use a static pulse.
- Content replaces skeleton with fade + rise of `distance.nudge` over `duration.base`, list rows staggered by `stagger.list`.
- Show nothing for the first `delay.loader`; cached content shows instantly and refreshes silently.
- Never: skeleton and spinner together; a centered spinner on an empty page for content screens.

## 5. Number change

- Money, counts, scores roll to the new value over `duration.deliberate` with tabular digits.
- A delta label ("+€120.00") fades in with semantic color and fades out after ~2 s.
- Never: instant jumps on prominent numbers; flashing the whole number red/green.

## 6. Inline validation

- Validate on blur first. After the first error, re-validate on every keystroke so it clears as soon as it's fixed.
- Message under the field names the problem and the fix. Positive confirmation where it builds trust (bank name after a valid IBAN/SWIFT, "Username available").
- On submit with errors: first invalid field shakes once (personality value), receives focus, error haptic.
- Never: "Please correct the highlighted field"; alert dialogs for field errors; validating while the user is still typing the first time.

## 7. Reversible action: toast with Undo

- If it can be undone, do it immediately and offer Undo. Don't ask first.
- Removed item collapses: opacity with `ease.exit` over `duration.quick`, height with `ease.standard` over `duration.base`.
- Toast enters from the bottom (or top on platforms where that's the convention) over `duration.base`, lives `toast.duration`, timer pauses while touched. One toast at a time; a new one replaces the old.
- Undo restores the item in its original position.
- Never: "Are you sure?" for reversible actions; stacking toasts.

## 8. Irreversible action: confirm sheet

- Only for things that can't be undone (delete account, delete card, cancel a sent transfer).
- Bottom sheet enters over `duration.slow` with `ease.enter`, leaves over `duration.base` with `ease.exit`. Scrim fades with it.
- Title is a question naming the object ("Delete 'Groceries' card?"). Body states the consequence. Safe button names what you keep ("Keep card"); destructive button names the act ("Delete card").
- The destructive color is reserved for this button app-wide.
- Haptic: warning when the sheet opens.
- Never: red on non-destructive buttons; "OK / Cancel" labels.

## 9. Success moment

- Tinted circle appears with `spring`, check draws in, title follows ~180 ms later, subtitle ~80 ms after that.
- States the result with real values ("€250.00 sent to Sam Lee · arriving today") and one next step.
- If a backend process continues, hand off to pattern 10. Never claim "done" if it isn't.
- Celebrations follow the celebration policy in `personalities.md`.
- Haptic: success.

## 10. Status tracker

- For any process longer than a few seconds: transfers, verification, delivery, uploads, report generation.
- Steps: done (filled, check), active (ring with slow pulse ~1.6 s), upcoming (muted). Connector line fills as steps complete over `duration.base`.
- Every step shows an estimate or a timestamp. Header shows "Step 2 of 3".
- Haptic: success on the final step only (if the user is watching).
- Never: an indeterminate spinner for multi-minute processes.

## Navigation (platform default)

Not a custom pattern: use the platform's push/pop, sheet and tab transitions. Custom page transitions per feature are forbidden. Shared-element transitions are allowed only where one object visibly continues (a card opening into its detail) and must use `duration.slow` + `ease.standard`.

## Mapping table template

| When the user… | Use pattern | Never use |
|---|---|---|
| Taps anything | 1 Press | Custom scale, ripple on iOS |
| Turns a setting on/off | 2 Toggle | Save button for one setting |
| Submits a form or payment | 3 Async button → 9 Success | Full-screen spinner |
| Opens a screen with remote data | 4 Skeleton | Spinner on blank page |
| Sees a balance or count change | 5 Number roll | Instant jump |
| Types into a field | 6 Inline validation | Alert for field errors |
| Archives, hides, mutes, removes | 7 Toast + Undo | Confirm dialog |
| Deletes something permanently | 8 Confirm sheet | Toast, system alert |
| Starts a long backend process | 10 Status tracker | "Done" screen that lies |
| Navigates | Platform transition | Custom per-feature transitions |

Replace the left column with the app's real actions when writing `MOTION_LANGUAGE.md`.
