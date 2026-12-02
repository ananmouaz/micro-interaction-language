# Motion personalities

Four base personalities. Pick one, then apply the intensity modifier. All values are a recommended standard aligned with Apple HIG and Material 3 motion guidance.

## Selection table (Suggest mode)

Score each signal you found in the app. The personality with the most points wins. Ties go to the calmer option.

| Signal found | Precise | Calm | Friendly | Expressive |
|---|---|---|---|---|
| Money, banking, trading, insurance, crypto | +3 | | | |
| B2B, admin, dashboards, enterprise SaaS | +3 | +1 | | |
| Health, medical, therapy, meditation, journaling | | +3 | | |
| Productivity, notes, calendar, email | +1 | +2 | | |
| Marketplace, food delivery, travel, e-commerce | | | +3 | |
| Social, messaging, community | | | +2 | +1 |
| Games, kids, language learning, habit streaks, fitness challenges | | | +1 | +3 |
| Regulated domain or large-money actions | +2 | +1 | | |
| Formal copy ("Your transfer has been initiated") | +1 | +1 | | |
| Playful copy, emoji, mascot, illustrations | | | +2 | +2 |
| Dark or navy palette, monochrome, tight sans-serif | +1 | | | |
| Saturated multi-color palette, rounded display font | | | +1 | +2 |
| User said "enterprise", "serious", "trust", "like Revolut/Wise/Stripe" | +3 | | | |
| User said "fun", "delightful", "like Duolingo" | | | +1 | +3 |

Recommended defaults per personality:

| | Precise | Calm | Friendly | Expressive |
|---|---|---|---|---|
| Intensity | Balanced | Subtle | Balanced | Rich |
| Haptics | Key moments | Key moments (softer) | Key moments | Rich |
| Celebrations | Never (milestones only if asked) | Never | Milestones only | Often |
| Reference apps | Revolut, Wise, Monzo, Stripe, Linear | Headspace, Calm, Things, Apple Health | Airbnb, Uber Eats, Shop, Slack | Duolingo, Strava challenges, Snapchat |

## Base tokens

| Token | Precise | Calm | Friendly | Expressive |
|---|---|---|---|---|
| `duration.instant` | 90 ms | 120 ms | 100 ms | 80 ms |
| `duration.quick` | 160 ms | 200 ms | 180 ms | 160 ms |
| `duration.base` | 240 ms | 300 ms | 260 ms | 280 ms |
| `duration.slow` | 360 ms | 420 ms | 380 ms | 420 ms |
| `duration.deliberate` | 520 ms | 640 ms | 560 ms | 700 ms |
| `ease.standard` | cubic-bezier(.2,0,0,1) | cubic-bezier(.4,0,.2,1) | cubic-bezier(.2,0,0,1) | cubic-bezier(.2,0,0,1) |
| `ease.enter` | cubic-bezier(0,0,0,1) | cubic-bezier(0,0,.2,1) | cubic-bezier(0,0,0,1) | cubic-bezier(0,0,0,1) |
| `ease.exit` | cubic-bezier(.3,0,1,1) | cubic-bezier(.4,0,1,1) | cubic-bezier(.3,0,1,1) | cubic-bezier(.3,0,1,1) |
| `spring` (damping ratio / response) | 0.85 / 0.35 s | 1.0 / 0.45 s (no overshoot) | 0.75 / 0.38 s | 0.6 / 0.42 s |
| `spring` CSS approximation | cubic-bezier(.34,1.36,.64,1) | cubic-bezier(.2,0,0,1) | cubic-bezier(.34,1.56,.64,1) | cubic-bezier(.34,1.8,.5,1) |
| `scale.press` button / card | 0.97 / 0.98 | 0.98 / 0.99 | 0.96 / 0.97 | 0.94 / 0.96 |
| `distance.nudge` | 4 px | 6 px | 6 px | 10 px |
| `stagger.list` (max items) | 30 ms (6) | 40 ms (5) | 35 ms (6) | 45 ms (8) |
| `delay.loader` | 400 ms | 400 ms | 400 ms | 300 ms |
| `minimum.loader` | 600 ms | 700 ms | 600 ms | 600 ms |
| `toast.duration` / with Undo | 4 s / 6 s | 5 s / 7 s | 4 s / 6 s | 3.5 s / 6 s |
| Shake on error | 280 ms, 5 px | none (color + message only) | 300 ms, 6 px | 340 ms, 8 px |
| Success mark | tinted circle + drawn check | soft fade-in check | circle pop + check | pop + particles allowed on milestones |

Exits always run about 30% shorter than entries and use `ease.exit`.

## Intensity modifiers

Apply on top of the base personality.

| Modifier | Subtle | Balanced | Rich |
|---|---|---|---|
| Durations | ×0.85 | ×1 | ×1.15 |
| Spring overshoot | remove (damping 1.0) | as base | damping −0.1 |
| `scale.press` | move halfway to 1.0 | as base | −0.01 |
| `distance.nudge` | −2 px (min 2) | as base | +4 px |
| List stagger | off | as base | as base |
| Number roll-ups | on for money only | on | on, with delta label |

Round durations to the nearest 10 ms.

## Haptic levels

| Event | Off | Key moments | Rich |
|---|---|---|---|
| Selection change (picker, segmented, slider detent) | – | selection | selection |
| Toggle | – | light impact | light impact |
| Primary action success (payment, booking, publish) | – | success notification | success notification |
| Validation error on submit | – | error notification | error notification |
| Destructive confirm opened | – | warning notification | warning notification |
| Pull to refresh trigger | – | – | light impact |
| Long press / drag pick-up | – | – | medium impact |
| Milestone / streak | – | success | success + custom pattern |

Calm uses the "Key moments" column but swaps impacts to `soft`.

## Celebration policy

- **Never**: success = check + text + next step. No confetti, no full-screen color.
- **Milestones only**: list the milestones explicitly in `MOTION_LANGUAGE.md` (first payment, goal reached, 30-day streak). Max one per session.
- **Often**: celebrations allowed on completion moments, still never on routine saves or settings, and always skippable.
