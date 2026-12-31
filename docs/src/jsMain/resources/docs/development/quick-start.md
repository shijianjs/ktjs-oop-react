---
sidebar_position: 1
title: Building and testing
---

# Building and testing

This page is for people changing the `ktjs-oop-react` repository. If you only consume the library, you
do not need anything on this page.

## Requirements

- JDK 21 or newer; the Gradle wrapper is checked in (9.4.1). The KSP processor compiles with JDK 21
  (`jvmToolchain(21)`).
- Node and npm are downloaded and driven by the Kotlin Gradle plugin; `kotlin.js.yarn=false` keeps npm.
- Chromium is downloaded by Playwright the first time a browser test runs.

## Build and test

```bash
./gradlew build                     # compile, Detekt, browser tests
./gradlew :ktjs-oop-react:jsBrowserTest
./gradlew :ktjs-oop-react-ksp:test  # annotation processor tests
./gradlew :demo:e2eTest             # Playwright against the bundled demo page
./gradlew :docs:docusaurusBuild     # documentation site
./gradlew pagesSite                 # docs at /, demo at /demo/, Dokka at /api/
```

`build` does not run the demo's end-to-end suite or assemble the Pages site: `jvmTest` is disabled to
keep `build` browser-free, and `e2eTest` is a separate verification task.

## Develop

```bash
./gradlew :docs:docusaurusStart          # dev server for this site
./gradlew :demo:jsBrowserDevelopmentRun  # dev server for the demo page
```

Docusaurus watches the site directory, so Markdown edits reload; Kotlin changes need
`./gradlew :docs:docusaurusSite` first, because the site imports the compiled module.

## Repository layout

| Path | Contents |
| --- | --- |
| `ktjs-oop-react` | annotations and runtime: states, islands, lists, actions, keys, error boundaries |
| `ktjs-oop-react-ksp` | KSP processor that emits the metadata table read at startup |
| `demo` | the reference consumer: annotated classes, MUI UI and the Playwright e2e suite |
| `docs/src/jsMain/kotlin` | site configuration and sidebars |
| `docs/src/jsMain/resources` | Markdown pages, MDX landing page, CSS, translations |
| `package.json` | the only place npm versions are declared (Dependabot maintains it) |

## Lock file

npm dependencies are resolved once for the whole workspace and pinned in
`kotlin-js-store/package-lock.json`. After adding or upgrading an npm dependency — or changing a
module's version — regenerate it:

```bash
./gradlew kotlinUpgradePackageLock
```

CI verifies the committed file, so a forgotten regeneration fails the build rather than drifting.

## More development docs

- `docs/development/parity.md`: what is implemented and what is still tracked against the TypeScript
  original.
