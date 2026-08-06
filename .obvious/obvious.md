# Obvious repo guidance

<!-- obvious-install: skill=autobuild-setup, skill-version=1.0.3, template-version=1 -->

This repo uses `.obvious/` for reviewed Autobuild guidance.

Before editing, suggest the smallest relevant set of `.obvious` files for the task. Match candidate files by reading their frontmatter.

## Codebase Map

See `.obvious/codebase-map.md`.

## Repo Guidance for Autobuild

This is a .NET Framework 4.8 ASP.NET MVC 5 web application. Key facts for agents:

- **Runtime:** .NET Framework 4.8 (Windows only, requires MSBuild from Visual Studio 2019+)
- **Package manager:** NuGet (packages.config style, not PackageReference)
- **Solution:** `SimpleFrameworkApp.sln` — single project `SimpleFrameworkApp.csproj`
- **Restore:** `nuget restore SimpleFrameworkApp.sln`
- **Build:** `msbuild SimpleFrameworkApp.sln /p:Configuration=Release`
- **CI:** GitHub Actions (`.github/workflows/build.yml`) — runs on `windows-latest` with `microsoft/setup-msbuild` and `NuGet/setup-nuget`
- **No test project** — no unit tests in this repo
- **No AGENTS.md, CLAUDE.md, or CONTRIBUTING.md** found

### Known Security Vulnerabilities (from NuGet restore audit)

| Package | Version | Severity | Advisory |
|---|---|---|---|
| jQuery | 3.4.1 | Moderate | GHSA-jpcq-cgw6-v4j6, GHSA-gxr4-xjj5-5px2 |
| jQuery.Validation | 1.17.0 | High | GHSA-jxwx-85vp-gvwm |
| Newtonsoft.Json | 12.0.2 | High | GHSA-5crp-9r3c-p9vr |

## Local Verification

> **Warning:** Running full-repo typecheck, lint, or tests may OOM or timeout in the sandbox for large repos.
> Use the scoped commands below when verifying changes.

### Verified Commands

- **Restore:** `nuget restore SimpleFrameworkApp.sln` — verified working on sandbox
- **Build:** NOT VERIFIED — MSBuild for .NET Framework 4.8 not available on sandbox (only MSBuild v4.0)
- **Test:** NOT VERIFIED — no test project in repo

### Scoped Workflow

1. **Restore packages:** `nuget restore SimpleFrameworkApp.sln`
2. **Build:** `msbuild SimpleFrameworkApp.sln /p:Configuration=Release` — requires Visual Studio 2019+ MSBuild, not available in sandbox
3. **Test:** N/A — no test project

## Sandbox Snapshot

- **Snapshot ID:** N/A
- **Captured:** N/A
- **Dev stack healthy:** No — MSBuild for .NET Framework 4.8 not available on sandbox

> **Note:** Snapshot skipped — dev stack not healthy. NuGet restore succeeded, but build and run require MSBuild from Visual Studio 2019+ which is not installed on the sandbox.

## Bibliography

Product Atlas nodes created during autobuild-setup install scan:

| Node | Type | Slug | ID |
|---|---|---|---|
| SimpleFrameworkApp | system | simple-framework-app | bib_MrTYiBcD |
| Build and Deploy Pipeline | infrastructure | simple-framework-app-ci | bib_r7VkuSuj |

2 nodes created (seed-level). For comprehensive Product Atlas coverage, load the `product-atlas-collection` skill.

## Runbooks

Populated by autobuild-runbooks skill when requested. See `.obvious/runbooks/` after that skill runs.
