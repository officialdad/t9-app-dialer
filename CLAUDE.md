# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## MCP Usage

- Use Context7 MCP for library and API documentation, including when generating code, setup, or configuration steps that depend on it. Do not wait for the user to ask.

## Project Overview

**T9 Dialer** - A minimal Android T9 predictive text app launcher built with Kotlin.

### Tech Stack
- **Language**: Kotlin 2.1.0
- **Build**: Android Gradle Plugin 8.7.3, Gradle 9.2.0 wrapper (Kotlin DSL)
- **Min SDK**: 23 (Android 6.0)
- **Target SDK**: 34 (Android 14)
- **Dependencies**: AndroidX Core KTX, AppCompat, Material Design, Coroutines

### Project Structure
```
app/
├── src/main/
│   ├── java/com/t9dialer/
│   │   └── T9Activity.kt      # Main (and only) activity
│   ├── res/
│   │   ├── layout/            # XML layouts (portrait)
│   │   ├── layout-land/       # Landscape layouts
│   │   ├── drawable/          # Icons and ripple effects
│   │   ├── values/            # Colors, strings, themes, styles
│   │   └── mipmap-*/          # App icons
│   └── AndroidManifest.xml
├── build.gradle.kts           # App-level build config
build.gradle.kts               # Project-level build config
settings.gradle.kts            # Project settings
```

### Build Commands (Termux)
- **Debug build**: `gradle assembleDebug`
- **Clean**: `gradle clean`
- **Install**: `termux-open app/build/outputs/apk/debug/app-debug.apk`

In Termux, run `termux-open` as the final step after a successful build so the user can test the app.

### Architecture Notes
- Single-activity app with dialog-style window
- Coroutines (`MainScope`) for async app loading and icon caching
- `SharedPreferences` for theme and icon pack persistence
- View recycling pool for search results performance
- Pre-computed T9 sequences for fast matching

### CI/CD
- release-please opens a release PR from the conventional commits on `main`. Merging it sets `versionName`, creates the `v*` tag, and publishes the GitHub release
- The published release starts the GitHub Actions build that attaches the signed APK
- Use the `/release` command to take a release through this flow

## Working Rules

### Git Workflow
- Use conventional commit messages. release-please derives the version and changelog from them
- Work on a feature branch and merge through a pull request
- Keep commits atomic and focused on a single change

### Quality
- Write tests for new features and bug fixes
- Update `README.md` when user-visible behavior changes

### Security
- Never commit sensitive information (API keys, passwords, tokens)
- Don't expose sensitive information in error messages
- Validate input data and sanitize outputs
- Follow the principle of least privilege
- Keep dependencies updated
