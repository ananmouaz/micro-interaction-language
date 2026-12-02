# Platform token code

Examples use **Precise / Balanced** values. Replace with the chosen personality's values. Match the project's folder and naming conventions; add to an existing design system when there is one.

## SwiftUI / UIKit

```swift
// DesignSystem/Motion.swift
import SwiftUI

enum Motion {
    enum Duration {
        static let instant: Double = 0.09
        static let quick: Double = 0.16
        static let base: Double = 0.24
        static let slow: Double = 0.36
        static let deliberate: Double = 0.52
    }
    enum Curve {
        static func standard(_ d: Double = Duration.base) -> Animation { .timingCurve(0.2, 0, 0, 1, duration: d) }
        static func enter(_ d: Double = Duration.slow) -> Animation { .timingCurve(0, 0, 0, 1, duration: d) }
        static func exit(_ d: Double = Duration.quick) -> Animation { .timingCurve(0.3, 0, 1, 1, duration: d) }
        static let spring: Animation = .spring(response: 0.35, dampingFraction: 0.85)
    }
    enum Scale { static let pressButton: CGFloat = 0.97; static let pressCard: CGFloat = 0.98 }
    static let nudge: CGFloat = 4
    static let listStagger: Double = 0.03
    static let loaderDelay: Double = 0.4
    static let loaderMinimum: Double = 0.6
}

/// Use instead of raw animations so Reduce Motion is respected everywhere.
extension Animation {
    static func motion(_ a: Animation) -> Animation? {
        UIAccessibility.isReduceMotionEnabled ? .easeInOut(duration: Motion.Duration.quick) : a
    }
}

struct PressStyle: ButtonStyle {
    var scale: CGFloat = Motion.Scale.pressButton
    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? scale : 1)
            .animation(configuration.isPressed ? Motion.Curve.standard(Motion.Duration.instant) : Motion.Curve.spring,
                       value: configuration.isPressed)
    }
}
```

```swift
// DesignSystem/Haptics.swift
import UIKit

enum Haptics {
    static func select()  { UISelectionFeedbackGenerator().selectionChanged() }
    static func light()   { UIImpactFeedbackGenerator(style: .light).impactOccurred() }   // Calm: .soft
    static func success() { UINotificationFeedbackGenerator().notificationOccurred(.success) }
    static func warning() { UINotificationFeedbackGenerator().notificationOccurred(.warning) }
    static func error()   { UINotificationFeedbackGenerator().notificationOccurred(.error) }
}
```
SwiftUI 17+: `.sensoryFeedback(.success, trigger: value)` is fine, but route the choice through `Haptics` naming in docs.

## Jetpack Compose

```kotlin
// ui/theme/Motion.kt
object Motion {
    object Duration { const val Instant = 90; const val Quick = 160; const val Base = 240; const val Slow = 360; const val Deliberate = 520 }
    val Standard = CubicBezierEasing(0.2f, 0f, 0f, 1f)
    val Enter = CubicBezierEasing(0f, 0f, 0f, 1f)
    val Exit = CubicBezierEasing(0.3f, 0f, 1f, 1f)
    fun <T> spring() = androidx.compose.animation.core.spring<T>(dampingRatio = 0.85f, stiffness = 320f)
    fun <T> standard(ms: Int = Duration.Base) = tween<T>(ms, easing = Standard)
    fun <T> enter(ms: Int = Duration.Slow) = tween<T>(ms, easing = Enter)
    fun <T> exit(ms: Int = Duration.Quick) = tween<T>(ms, easing = Exit)
    const val PressButton = 0.97f; const val PressCard = 0.98f
    val Nudge = 4.dp
}

fun Modifier.press(interaction: MutableInteractionSource, scale: Float = Motion.PressButton) = composed {
    val pressed by interaction.collectIsPressedAsState()
    val s by animateFloatAsState(if (pressed) scale else 1f,
        if (pressed) Motion.standard(Motion.Duration.Instant) else Motion.spring(), label = "press")
    graphicsLayer { scaleX = s; scaleY = s }
}
```
Reduced motion: read `Settings.Global.ANIMATOR_DURATION_SCALE`; Compose already scales tweens, but check it to swap movement for fades.

```kotlin
// ui/theme/Haptics.kt  (view = LocalView.current)
object Haptics {
    fun select(v: View) = v.performHapticFeedback(HapticFeedbackConstants.CLOCK_TICK)
    fun light(v: View) = v.performHapticFeedback(HapticFeedbackConstants.KEYBOARD_TAP)
    fun success(v: View) = v.performHapticFeedback(if (Build.VERSION.SDK_INT >= 30) HapticFeedbackConstants.CONFIRM else HapticFeedbackConstants.CONTEXT_CLICK)
    fun error(v: View) = v.performHapticFeedback(if (Build.VERSION.SDK_INT >= 30) HapticFeedbackConstants.REJECT else HapticFeedbackConstants.LONG_PRESS)
    fun warning(v: View) = v.performHapticFeedback(HapticFeedbackConstants.LONG_PRESS)
}
```

## React Native (Reanimated + expo-haptics)

```ts
// src/theme/motion.ts
import { Easing, ReduceMotion } from 'react-native-reanimated';

export const duration = { instant: 90, quick: 160, base: 240, slow: 360, deliberate: 520 } as const;
export const easing = {
  standard: Easing.bezier(0.2, 0, 0, 1),
  enter: Easing.bezier(0, 0, 0, 1),
  exit: Easing.bezier(0.3, 0, 1, 1),
};
export const spring = { damping: 20, stiffness: 260, mass: 1, reduceMotion: ReduceMotion.System };
export const timing = (d: keyof typeof duration = 'base', e: keyof typeof easing = 'standard') =>
  ({ duration: duration[d], easing: easing[e], reduceMotion: ReduceMotion.System });
export const scale = { pressButton: 0.97, pressCard: 0.98 };
export const nudge = 4;
export const listStagger = 30;
export const loader = { delay: 400, minimum: 600 };
export const toast = { duration: 4000, withUndo: 6000 };
```

```ts
// src/theme/haptics.ts
import * as H from 'expo-haptics';
export const haptics = {
  select: () => H.selectionAsync(),
  light: () => H.impactAsync(H.ImpactFeedbackStyle.Light),
  success: () => H.notificationAsync(H.NotificationFeedbackType.Success),
  warning: () => H.notificationAsync(H.NotificationFeedbackType.Warning),
  error: () => H.notificationAsync(H.NotificationFeedbackType.Error),
};
```

## Flutter

```dart
// lib/theme/motion.dart
class Motion {
  static const instant = Duration(milliseconds: 90);
  static const quick = Duration(milliseconds: 160);
  static const base = Duration(milliseconds: 240);
  static const slow = Duration(milliseconds: 360);
  static const deliberate = Duration(milliseconds: 520);
  static const standard = Cubic(0.2, 0, 0, 1);
  static const enter = Cubic(0, 0, 0, 1);
  static const exit = Cubic(0.3, 0, 1, 1);
  static const pressButton = 0.97, pressCard = 0.98;
  static bool reduced(BuildContext c) => MediaQuery.of(c).disableAnimations;
}
// Haptics: HapticFeedback.selectionClick / lightImpact / heavyImpact (error) / mediumImpact (success).
```

## Web (CSS + optional JS)

```css
/* src/styles/motion.css */
:root {
  --duration-instant: 90ms; --duration-quick: 160ms; --duration-base: 240ms;
  --duration-slow: 360ms; --duration-deliberate: 520ms;
  --ease-standard: cubic-bezier(.2,0,0,1); --ease-enter: cubic-bezier(0,0,0,1);
  --ease-exit: cubic-bezier(.3,0,1,1); --ease-spring: cubic-bezier(.34,1.36,.64,1);
  --scale-press: .97; --nudge: 4px; --stagger: 30ms;
}
@media (prefers-reduced-motion: reduce) {
  :root { --nudge: 0px; --scale-press: 1; --stagger: 0ms; }
  *, *::before, *::after { animation-duration: 1ms !important; animation-iteration-count: 1 !important; transition-duration: 1ms !important; }
}
.pressable { transition: transform var(--duration-instant) var(--ease-standard); }
.pressable:active { transform: scale(var(--scale-press)); }
```
Framer Motion: export the same values from `motion.ts` (`transition={{ duration: 0.24, ease: [0.2,0,0,1] }}`) and use `useReducedMotion()`. Web has no reliable haptics; `navigator.vibrate` only on Android Chrome, so treat haptics as mobile-only.

## Lint rule ideas

- ESLint `no-restricted-syntax` on numeric literals inside `withTiming`, `withSpring`, `animate`, `transition` props outside `theme/motion.ts`.
- Stylelint: disallow raw `ms`/`s` values and `cubic-bezier(` outside `motion.css`.
- SwiftLint custom rule: regex `\.(easeIn|easeOut|easeInOut|linear|spring)\(` or `withAnimation\(\.` outside `DesignSystem/`.
- Detekt / Android Lint: flag `tween(` and `performHapticFeedback(` outside `ui/theme/`.
