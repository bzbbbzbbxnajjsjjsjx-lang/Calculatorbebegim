# Working with Calculator as an AI agent

Calculator (`com.example.calculatorapp`) is an Android app written in Kotlin with Jetpack Compose and Material 3. Single module `:app`.

## Build
- Always use flavor-prefixed/variant tasks: `:app:testDebugUnitTest`, `:app:lintDebug`, `:app:assembleDebug`.
- JDK 17, Gradle 8.2.1, compileSdk/targetSdk 34, minSdk 26.
- Run unit tests before claiming a change works.

## Material 3 — strict guidelines
1. All UI uses `androidx.compose.material3`. Never introduce Material 2.
2. Use `MaterialTheme.colorScheme`, `MaterialTheme.typography`, `MaterialTheme.shapes` only. No hardcoded colors/sizes/radii.
3. Consult official Compose/Material 3 docs before implementing components; training data lags.
4. Respect M3 motion, elevation, state-layer specs; don't invent custom equivalents.

## Anti-Slop (zero tolerance)
- No gradients as surface fills.
- No glassmorphism / blurred backgrounds.
- No fake drop shadows / glow effects.
- No colored card borders (neutral outline/outlineVariant only).
- No arbitrary hex codes inline; colors come from theme.

## Platform-first
- Default to library implementations. Hand-roll only when verifiably absent, and document why.
- Check `gradle/libs.versions.toml` (or `app/build.gradle.kts`) before adding deps.
- Never hand-roll security/crypto.

## Performance
- Hoist state, use `remember`/`derivedStateOf`/`rememberSaveable`.
- Lazy containers with stable `key`s.
- No blocking I/O on main thread.
- Structured concurrency with correct dispatchers.

## DI
- Constructor injection by default. No new `getInstance()` calls.
- Incremental migration; preserve lifecycle/cardinality.
