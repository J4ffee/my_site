# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **IntelliJ Platform plugin** written in Kotlin. It currently provides a tool window that displays a random number with a shuffle button — serving as a scaffold for further development.

- **Plugin ID:** `com.example.my_site`
- **Target IDE:** IntelliJ IDEA 2025.3.5
- **Build system:** Gradle with Kotlin DSL
- **Language:** Kotlin (JVM)

## Build & Development Commands

All commands use the Gradle wrapper (`./gradlew`):

| Task | Command |
|------|---------|
| Run plugin in sandbox IDE | `./gradlew runIde` |
| Run tests | `./gradlew check` |
| Run single test class | `./gradlew test --tests "com.example.MyTestClass"` |
| Verify plugin compatibility | `./gradlew verifyPlugin` |
| Build plugin distribution | `./gradlew buildPlugin` |
| Publish plugin | `./gradlew publishPlugin` |

## Architecture

**Plugin entry point:** `src/main/resources/META-INF/plugin.xml` — declares the plugin ID, dependencies, resource bundles, and extension points (e.g., tool windows).

**Source code** lives in `src/main/kotlin/` under the `com.example` package:
- `MyToolWindowFactory` — creates tool window content; implements `ToolWindowFactory`
- `MyMessageBundle` — wrapper around IntelliJ's `DynamicBundle` for i18n strings

**Localizable strings** are in `src/main/resources/messages/MyMessageBundle.properties`. Use `MyMessageBundle.message("key", params)` to access them — do not hardcode user-facing strings.

**Key dependency versions** are managed in `gradle/libs.versions.toml` (version catalog). Gradle plugin versions are in `settings.gradle.kts`.

## IntelliJ Plugin Conventions

- Use `DynamicBundle` and `.properties` files for all user-facing text.
- Register extensions (tool windows, services, actions) in `plugin.xml` under `<extensions>`.
- The plugin depends on `com.intellij.modules.platform` — no Java-specific APIs are available unless `com.intellij.java` is added as a bundled plugin dependency.