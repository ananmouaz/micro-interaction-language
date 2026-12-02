# Auditing current interactions

Goal: list every place that animates, gives feedback or loads, and map each to the pattern it should use. Use ripgrep (`rg`) or the Grep tool. Exclude `node_modules`, `Pods`, `build`, generated code.

## Searches per stack

| Stack | What to search |
|---|---|
| SwiftUI | `withAnimation`, `\.animation\(`, `\.transition\(`, `\.spring\(`, `easeInOut`, `matchedGeometryEffect`, `ProgressView`, `\.redacted\(`, `\.alert\(`, `confirmationDialog`, `sensoryFeedback`, `FeedbackGenerator` |
| UIKit | `UIView.animate`, `UIViewPropertyAnimator`, `CABasicAnimation`, `UIActivityIndicatorView`, `UIAlertController`, `FeedbackGenerator` |
| Compose | `animate\w*AsState`, `AnimatedVisibility`, `Crossfade`, `tween\(`, `spring\(`, `CircularProgressIndicator`, `Snackbar`, `AlertDialog`, `performHapticFeedback` |
| React Native | `Animated\.`, `withTiming`, `withSpring`, `LayoutAnimation`, `ActivityIndicator`, `Alert\.alert`, `Toast`, `Haptics\.`, `react-native-skeleton`, `Moti` |
| Flutter | `AnimationController`, `AnimatedContainer`, `Tween<`, `CircularProgressIndicator`, `showDialog`, `SnackBar`, `HapticFeedback` |
| Web | `transition:`, `animation:`, `@keyframes`, `cubic-bezier`, `framer-motion`, `motion\.`, `spinner`, `skeleton`, `toast`, `window\.confirm`, `alert\(` |

Also search copy for vague errors: `correct the highlighted`, `something went wrong`, `invalid input`, `Are you sure`.

## What to record

For each hit, one row:

| Screen / file:line | Now | Should be | Effort |
|---|---|---|---|
| `Send/AmountView.swift:88` | `.easeInOut(duration: 0.3)` on amount | Pattern 5, `duration.deliberate` | S |
| `Cards/CardDetail.kt:142` | `AlertDialog` for "Hide card" | Pattern 7, toast + Undo | M |

Effort: S = swap a value or call; M = swap a component; L = restructure a flow (e.g. add a status tracker).

## Summary block at the top of MOTION_AUDIT.md

- Total hits, and how many already match the language.
- Distinct durations found (e.g. "14 different durations between 0.1 s and 0.8 s") and distinct curves. This number is the clearest proof of drift.
- Count per pattern of violations.
- Top 5 fixes by visibility (home, primary action flow, onboarding first).
