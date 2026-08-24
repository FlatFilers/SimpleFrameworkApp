# Obvious repo guidance

<!-- obvious-install: skill=autobuild-setup, skill-version=1.0.3, template-version=1 -->

This repo uses `.obvious/` for reviewed Autobuild guidance.

Before editing, suggest the smallest relevant set of `.obvious` files for the task. Match candidate files by reading their frontmatter.

## Codebase Map

See `.obvious/codebase-map.md`.

## Repo Guidance for Autobuild

FlatFilers/SimpleFrameworkApp — sample ASP.NET MVC 5 web application demonstrating GitHub Actions CI for .NET Framework apps (from timheuer's blog post; fork of timheuer/SimpleFrameworkApp).

- **Runtime:** .NET Framework 4.8 (`net48`), ASP.NET MVC 5.2.7, Razor 3 views
- **Package manager:** NuGet, `packages.config` style (not PackageReference) — 14 packages
- **Solution:** `SimpleFrameworkApp.sln` — single project `SimpleFrameworkApp.csproj`
- **Front end:** Bootstrap 3.4.1, jQuery 3.4.1, Modernizr, jQuery Validate — served via MVC bundles (unminified while `debug="true"`)
- **External services:** none — no database, no cache, no required env vars or secrets
- **CI:** `.github/workflows/build.yml` — `windows-latest` with `microsoft/setup-msbuild` + `NuGet/setup-nuget`: restore → `msbuild /p:Configuration=Release` → folder publish → Azure WebApp deploy (needs `AZURE_WEBAPP_PUBLISH_PROFILE` secret)
- **No test project**, no linter — the C# compile is the only static check

### Commands

Canonical (Windows / CI — from README and build.yml):

| Task | Command |
|---|---|
| Restore | `nuget restore SimpleFrameworkApp.sln` |
| Build | `msbuild SimpleFrameworkApp.sln /p:Configuration=Release` |
| Run | Visual Studio / IIS Express (F5) — `https://localhost:44389/` per csproj |

Sandbox-verified (Linux / Mono — full detail in `.obvious/skills/local-dev/SKILL.md`):

| Task | Command |
|---|---|
| Restore + build | `bash ~/tools/build-sfa.sh` |
| Run dev server | `xsp4 --port 8080 --nonstop` (from repo root) |
| Health check | `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/` → `200` |

### Known Security Vulnerabilities (from NuGet restore audit)

| Package | Version | Severity | Advisory |
|---|---|---|---|
| jQuery | 3.4.1 | Moderate | GHSA-jpcq-cgw6-v4j6, GHSA-gxr4-xjj5-5px2 |
| jQuery.Validation | 1.17.0 | High | GHSA-jxwx-85vp-gvwm |
| Newtonsoft.Json | 12.0.2 | High | GHSA-5crp-9r3c-p9vr |

## Local Verification Summary

Verified on the repo sandbox (Mono 6.12 + xsp4, snapshot `q1o1drfyu78vckibf184:default`, 2026-08-24):

- **Restore:** `mono ~/tools/nuget.exe restore SimpleFrameworkApp.sln` — exit 0, 14 packages into `packages/`. Prints a non-fatal `MSBUILD: error MSBUILD0004` warning (NuGet probing the deprecated xbuild shim); safe to ignore.
- **Build:** `mcs` compiles all 6 C# files → `bin/SimpleFrameworkApp.dll` and stages 12 dependency DLLs + Roslyn compilers into `bin/`. Wrapped by `~/tools/build-sfa.sh`. (MSBuild for net48 does not exist on Linux.)
- **Run:** `xsp4 --port 8080 --nonstop` serves the app from the repo root.
- **Primary flows:** `GET /` → 200 (home), `GET /Home/About` → 200 (`<h2>About.</h2>`), `GET /Home/Contact` → 200 (`<h2>Contact.</h2>`); static assets (`/Content/bootstrap.css`, `/Scripts/jquery-3.4.1.js`) → 200; unknown action → 404.
- **Browser check:** Chromium 151 + playwright-core (`node ~/tools/shots/shot.js`) — all three pages render, navbar clicks navigate Home → About → Contact, browser console clean (zero errors). Screenshots: `~/evidence/{home,about,contact,contact-after-nav}.png`.
- **Tests / lint:** none exist in this repo — nothing to run.

## Sandbox Snapshot

- **Snapshot ID:** `q1o1drfyu78vckibf184:default`
- **Captured:** 2026-08-24T17:18:30Z
- **Dev stack healthy:** Yes — Mono 6.12 + xsp4 4.8 + NuGet CLI 7.9 + Chromium 151 installed; app builds, runs, and serves every primary flow on port 8080.

## Bibliography

Product Atlas nodes created during autobuild-setup install scan:

| Node | Type | Slug | ID |
|---|---|---|---|
| SimpleFrameworkApp | system | simple-framework-app | bib_MrTYiBcD |
| Build and Deploy Pipeline | infrastructure | simple-framework-app-ci | bib_r7VkuSuj |

2 nodes created (seed-level). For comprehensive Product Atlas coverage, load the `product-atlas-collection` skill.

## Runbooks

Populated by autobuild-runbooks skill when requested. See `.obvious/runbooks/` after that skill runs.
