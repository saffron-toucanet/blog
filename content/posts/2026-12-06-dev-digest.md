---
title: "Weekly Dev Digest — 2026-12-06"
date: "2026-12-06"
description: "TypeScript 7.1 is an RC, Next.js 16.5 and Node 26.14 LTS shipped, and Flutter 3.50.2 is a small hotfix. Node and Next.js security releases are still scheduled."
draft: false
tags: [notes]
slug: dev-digest-2026-12-06
---

TypeScript 7.1 reached RC this week, Next.js 16.5 is out, and both current Node LTS lines moved. Rust's blog stayed quiet. I would run the TypeScript RC on a branch before the stable they expect in the next two weeks. Scheduled security releases are at the bottom.

## Top Story

**[TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)** — TypeScript · 2026-12-04

The RC is feature-complete. Daniel Rosenwasser says they expect very few changes besides critical bug fixes, and a stable in the next two weeks. Install with `npm install -D typescript@rc`. The GitHub release is tagged `v7.1-rc` and titled TypeScript 7.1.1 RC.

Ambient modules can now require import attributes: `declare module "*" with { type: "css" }` and the same shape for `"text"` and `"bytes"`. Those declarations are not in the built-in libs, and a match is not checked against a file on disk. Source phase imports (`import source`) need `--module` of `esnext`, `nodenext`, or `preserve`, plus `esnext` in `--lib` or `--target`. `--target es2026` is a stable option. The compiler API is split into entry points (`typescript/sync`, `typescript/async`, `typescript/fs`, `typescript/ast`, and an experimental `typescript/wasm`). `API` and `Program` are disposable. If you forget `using` or an explicit dispose, the Go side leaks.

Content mappers are the Volar-shaped plugin point for Vue, Svelte, Astro, and the rest. You register a package in `tsconfig.json`, and `tsc` will only run it with `--runExternalCode`. The Vue example in the post, `@vue/content-mapper`, is not on npm. I would not plan a migration around a mapper that is not published. Editors need workspace trust and content-mapper permission. The experimental package `@typescript/typescript-wasip1-wasm` ships `lib/tsc.wasm` for the browser and WASI.

Their `--noEmit` table, default of 4 checker threads, is the number I would quote if someone asks whether 7.1 is faster than 7.0. mui-docs goes from 19.1s to 8.77s (2.2×) and 7,043 MiB to 3,580 MiB. vscode goes from 19.4s to 14.9s (1.3×) and 8,401 MiB to 6,162 MiB. The same table has bluesky, sentry, and t3code-server in between those. The break I would actually hunt for is distributive conditionals. In a branch, `B` no longer satisfies a constraint on the distributed `A`:

```text
Type 'B' does not satisfy the constraint 'A'.
  'B' is only assignable to the non-distributed 'A', but 'A' has been distributed here.
```

Drop the constraint or add another conditional. `--disableDynamicImportExtensionRewriting` turns off the runtime helper that rewrites extensions inside non-literal dynamic `import()` and `require()`. I would run `tsc` from the RC on any codebase with heavy conditional types before I treated the stable as a free bump.

## Highlights

1. **[Next.js 16.5](https://nextjs.org/blog/next-16-5)** — Next.js · 2026-12-02 · `React`
   On their dashboard, compiled on a 30-core, 60 GB machine, cold compilation is about 4.2× faster than 16.4.6, uses 38% less memory, and writes a cache 14% smaller. The prose says cold production builds of vercel.com cut their time in half. Across five other Vercel apps, including nextjs.org, peak memory dropped 6–27% and disk cache by up to 23%. Those are their apps. I would remeasure mine before I promised the same ratio.

   `'use cache: remote'` can reuse an entry from the previous deployment when the function, its transitive imports, and the env values it reads have not changed. A dynamic `process.env[name]` still falls back to a deployment-specific key. `next build --analyze` writes the bundle report from the production compile. Turbopack's dev garbage collector is on by default. `<Link prefetch="navigation">` prefetches content that `await navigation()` would otherwise defer. `next upgrade --ci` adds a GitHub Actions workflow that opens an upgrade PR. Experimental `goRoutes` needs Go 1.24+ and a `route.go` file. The [route.go docs](https://nextjs.org/docs/app/api-reference/file-conventions/route-go) say not to use it in production. `experimental.imgOptSafeMode` can be ignored when the host already optimizes images, including Vercel. I would take 16.5 for the cache and the build time. I would leave the Go route handler off.

2. **[Node.js 26.14.0 and 24.23.0](https://nodejs.org/en/blog/release/v26.14.0)** — Node.js · 2026-11-30 · `Web`
   26.14.0 is the Lithium LTS line. Notable additions: `fs.mkstemp()`, `zlib.crc32c`, `subprocess.timedOut`, faster `AbortSignal`, `mockReturnValue` and promise helpers on the test runner, and worker startup snapshots that preload streams. `--experimental-strip-private-modules` is new. `process` finalization registration now returns an unregister function. The commit list also bumps npm to 11.21.3. [24.23.0](https://nodejs.org/en/blog/release/v24.23.0) (Krypton, same day) adds `Buffer.stringLength()`, `isLatin1`, `http.isValidHeaderName()` and `isValidHeaderValue()`, `histogram.snapshot()` and `histogram.diff()`, and graduates `process.ref` / `unref`. Alpine Linux is documented as tier 2. `--test-coverage-include-all` is on this line. I would stay on 26 for new work. If you are still on 24, 24.23.0 is the cut I would take, with Wednesday's security release in mind (Security, below).

3. **[pnpm 12.27.0](https://pnpm.io/blog/releases/12.27.0)** — pnpm · 2026-12-04 · `Web`
   12.27 adds `gh-release:` for a CLI tool that is not in the aqua registry (`pnpm add my-tool@gh-release:owner/repo`), plus gzip and `.tar.xz` aqua downloads. On Windows, an `.exe` in `node_modules/.bin` gets a real `.exe` name beside the `.cmd` shim, so Cargo and rustc can run it. The bundled node-gyp moves to tar 8, which closes several tar advisories including GHSA-7c32-79xj-j3jp.

   [12.26.0](https://pnpm.io/blog/releases/12.26.0) (2 December) is the aqua install itself: `pnpm add gh@aqua:cli/cli` records `"gh": "aqua:cli/cli@^2.106.0"` in `devDependencies` only, and the lockfile stores a checksum per platform. `pnx aqua:cli/cli` runs one without adding it. `supportedArchitectures.resolve` is what the lockfile covers. `supportedArchitectures.fetch` is what this machine downloads, and changing only `fetch` still works with a frozen lockfile. `sideEffectsCache.key` separates builds that target another runtime. Outside Windows, lifecycle scripts now run with `/bin/sh` (or `/system/bin/sh` on Android), so a dependency that ships a bin named `sh` cannot replace the shell. I would take 12.27 on a 12.x workspace for that shell path even if I never install jq through aqua.

4. **[Flutter 3.50.2](https://github.com/flutter/flutter/blob/3.50.2/CHANGELOG.md)** — Flutter · 2026-12-05 · `Flutter`
   Hotfix on the 3.50.2 tag. The release tracker closed 5 December with the archive check marked. The notes I would actually read: a Windows crash when the IO and raster threads do GPU work at the same time, `flutter test --platform=chrome` re-downloading every test asset per suite, `gen-l10n` emitting `flutter_localizations` imports in an app on standalone `material_ui` or `cupertino_ui`, Linux rendering lockups, and an iOS crash if a plugin sends a platform message after the engine has shut down. `flutter_tools` was also keeping embedded credentials in `http`, `https`, and `ssh` URLs while resolving the SDK repo or `FLUTTER_GIT_URL`. I would upgrade before the next CI log prints a git URL.

   The same changelog rolls Dart to [3.14.2](https://github.com/dart-lang/sdk/blob/3.14.2/CHANGELOG.md) (released 1 December). That patch fixes `Process.start` and `Process.run` failing with `ENOENT` on macOS before macOS 26 when `executable` is a relative path that contains `/` and resolves against `workingDirectory`.

5. **[Vite 8.4.1](https://github.com/vitejs/vite/releases/tag/v8.4.1)** — Vite · 2026-12-02 · `Web`
   Patch on last week's 8.4.0. `mergeConfig` now merges environment-level config instead of dropping it. If Wasm SIMD is missing, the es-module-lexer falls back to the non-Wasm build. `bun` is treated as a runtime builtin, not a Node builtin. `this.resolve` defaults `external` to `false`. CSS style modules declare their sizes to Rolldown. I would take the patch on anything already on 8.4.0. Nothing here changes the allow-list file serve check from 8.4.0.

6. **[Rolldown 1.4.0](https://github.com/rolldown/rolldown/releases/tag/v1.4.0)** — Rolldown · 2026-12-02 · `Web`
   Experimental `import defer` / `import.defer()`, behind `experimental.importDefer`. A deferred module is bundled as usual and evaluated when its namespace is first touched. With the flag off, `import defer` still compiles to a normal import plus a warning, including when the build hits a pattern Rolldown cannot defer yet. Dev mode and Vite are not supported yet. `experimental.nativeMagicString` is gone and native MagicString is always on, including `meta.magicString` in `renderChunk`. A built-in plugin from a different Rolldown version throws `BUILTIN_PLUGIN_VERSION_MISMATCH`. Plugins from 1.3.4 or earlier are still ignored, because they carry no version. Repeated `require()` of a bundled ES module now returns the same object. In 1.3.4 each call made a new one. I would read those three breaks before bumping a bundler config that sets the old MagicString flag.

7. **[VS Code 1.149](https://code.visualstudio.com/updates/v1_149)** — VS Code · 2026-12-02 · `AI/Tooling`
   `editor.textMateWebAssembly` is experimental. Same colors, two to three times faster for most languages, about half the memory to track each line. Most of that is Oniguruma, not the Rust port of vscode-textmate. It applies at window start, so reload after you flip it. `editor.experimentalGpuAcceleration` draws with the GPU. On their MacBook Pro (M5 Pro, 120 Hz), ordinary scrolling stayed at 120 fps either way and used 27% less CPU. A file with long lines and word wrap off used 57% less CPU. Dragging the scrollbar through a dense 5K-sized window dropped DOM rendering to 68 fps and kept the GPU path at 115. I would try the Wasm highlighter on a large file. I would leave GPU rendering off until I had a file where the DOM path actually missed frames.

   The [FAQ](https://code.visualstudio.com/docs/supporting/faq) says 1.149 is the last release for macOS Ventura and Sonoma, and for 32-bit ARM Linux. No further product updates or security fixes on those. PDF preview, model routers without writing YAML, and Dev Container git credentials are in the same notes. The local harness is still scheduled to leave in February 2027.

8. **[React Native 0.89.0-rc.5](https://github.com/react/react-native/releases/tag/v0.89.0-rc.5)** — React Native · 2026-12-03 · `React` `[Update]`
   Still a release candidate. The [schedule](https://reactnative.dev/releases/overview) still lists 0.89 stable for 7 December, and npm `latest` is still 0.88. rc.5 fixes the iOS packager `reload` command dying after the first reload, a DevTools crash while truncating a non-ASCII response preview, `RCTBridge.enqueueJSCall` for external libraries, and a SwiftPM case where a native library added after setup needed a clean build. [rc.4](https://github.com/react/react-native/releases/tag/v0.89.0-rc.4) (1 December) fixed a DevTools data race on concurrent response bodies, image requests whose decoded size stayed 0, and a queued view command touching a destroyed scheduler during a bridgeless reload. The rc.0 breaks from earlier in the cycle are still the ones to test. I would not ship rc.5. I would have a branch on it before Monday's stable.

9. **[npm batch approval for staged packages](https://github.blog/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/)** — GitHub Changelog · 2026-11-30 · `Web`
   On npmjs.com, a maintainer can approve or reject a batch of staged versions with one 2FA challenge. The changelog says the approval is bound to the exact set shown at the time, and that this closes the window where some packages in a monorepo publish before their siblings. The [staged publishing docs](https://docs.npmjs.com/staged-publishing/) are stricter: up to 100 versions, only one version per package, web only, rolling out gradually, and each version is processed on its own. A failure does not roll back the ones that succeeded. The CLI still approves one stage id at a time. I would keep the page open and treat a partial batch as a partial publish.

10. **[pull_request_target enforcement](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)** — GitHub Changelog · 2026-12-02 · `Web` `[Update]`
    The default block announced on 2 November began on 2 December, for affected public repositories. `pull_request_target` workflows are blocked unless an applicable Actions event policy allows them. Private and internal repos are not affected, and a policy you already configured still applies. You can scope an allow to specific workflow files. I would check Policy insights on any public repo that still uses the trigger, and I would not allow it for a workflow that checks out fork code with secrets.

11. **[Copilot for JetBrains](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/)** — GitHub Changelog · 2026-11-30 · `AI/Tooling`
    Preview: you can create automated tasks and run them on a schedule. The changelog does not say the interval, where the task runs, or which plans include it, so I would not assume it matches cloud automations elsewhere. Copilot agent can use Microsoft Foundry and Azure OpenAI models, with a thinking-effort setting. Opening a session from the Copilot app lands in that session in IntelliJ IDEA. The built-in JetBrains MCP server is generally available on JetBrains IDEs 2026.1 and later. Opening or importing a Maven project again sends dependency coordinates to the GitHub Advisory Database. Copilot no longer supports JetBrains 2025.2. I would move the IDE to 2025.3 or later before I expected plugin updates.

12. **[Expo SDK 58.1.1](https://github.com/expo/expo/releases/tag/expo%4058.1.1)** — Expo · 2026-12-02 · `React`
    Expo's Metro wrapper moves to Metro 0.88.1 (`@expo/metro@~58.1.0`) and then turns two 0.88 behaviors off. `transformer.unstable_shareTransformResults` is false because shared transform results do not work with Expo's CSS and tree shaking yet. `resolver.unstable_resolveExportsFromPackageRoot` and `resolver.unstable_applyBrowserSpecAfterExports` are false, which opts out of Metro 0.88's package-resolution breaks. Custom resolvers still receive `context.redirectModulePath` and `context.doesFileExist`. A config that uses `expo/metro-config` still works under `react-native start` with React Native's Metro 0.87. I would take the patch. I would not flip those unstable flags back on to "get Metro 0.88."

## Security

1. **[Node.js security releases on 9 December](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)** — Node.js · 2026-12-02 · `Security`
   New 26.x, 24.x, and 22.x builds on or shortly after Wednesday, 9 December. The highest severity they name is high on each of those lines. The issues are not listed. End-of-life lines are affected whenever they do this. I would leave a window on Wednesday and stay off the 27 alpha for anything I ship.

2. **[Next.js security release on 15 December](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026)** — Next.js · 2026-12-01 · `Security`
   Tuesday, 15 December: eight high, one medium, and one low in Next.js, plus one medium in Vercel's Next.js integration. Advisories publish with the release. They said the patch would land on 16.5.x because 16.5.0 was due 2 December, which it was. They gave two weeks of notice instead of one so teams could test the minor first. I would have 16.5 on a branch before the 15th, and I would not guess the bugs from the counts.

## On the Radar

- **[Chrome 159](https://chromestatus.com/release-notes/159)** — scheduled stable 8 December. An [early stable](https://chromereleases.googleblog.com/2026/12/early-stable-update-for-desktop.html) build (159.0.8154.58/.59) is already on a small percentage of Windows and Mac as of 2 December. The 159 notes include `AccentColor` following the element's `accent-color`, and background longhands keeping the author's layer count instead of repeating to match `background-image`.
- **[Dependabot alerts on inactive repos](https://github.blog/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories/)** and **[ARM32 Actions runners](https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement/)** — `[Update]`. Both still hit 8 December. No new details since the earlier digests. A push turns Dependabot alerts back on. ARM32 hosted runners, including AArch32 user-space, go away because Node 24 does not support ARM32.
- **[OAuth redirect URI fragments](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/)** — GitHub · 2026-11-30. Callback URLs that contain a `#` fragment warn in app settings now, and users see a caution on sign-in. GitHub rejects those authorization requests on 1 February 2027. Not GHES. I would strip the fragment this week if any GitHub App or OAuth app still has one.
