---
name: local-dev
description: Build and run SimpleFrameworkApp (ASP.NET MVC 5 / .NET Framework 4.8) locally in the repo sandbox using Mono + xsp4
---

# Local Dev — SimpleFrameworkApp

Durable record of the verified local dev environment (onboarded 2026-08-24, sandbox snapshot `q1o1drfyu78vckibf184:default`).

## Environment (baked into the sandbox snapshot)

- Debian 13 (trixie), Mono 6.12.0.199 (`mono`, `mcs`, `gacutil` via apt `mono-complete`)
- xsp4 4.8 built from source (github.com/mono/xsp @ 3330ff0), installed to `/usr/local/bin/xsp4`, assemblies registered in the mono GAC
- NuGet CLI 7.9.0 at `~/tools/nuget.exe`
- Build script `~/tools/build-sfa.sh`
- Chromium 151 + playwright-core at `~/tools/shots/` for browser verification

## One-time setup (only when rebuilding the sandbox from scratch)

1. `sudo apt-get install -y mono-complete libtool-bin autoconf automake libtool gettext pkg-config unzip chromium`
2. Build xsp: `git clone --depth 1 https://github.com/mono/xsp /tmp/xsp && cd /tmp/xsp && ./autogen.sh --prefix=/usr/local && make -j4 && sudo make install`
3. Register xsp in the mono GAC (without this xsp4 dies with `Could not load the file 'xsp4'`):
   `sudo gacutil -i /usr/local/lib/mono/4.5/xsp4.exe && sudo gacutil -i /usr/local/lib/mono/4.5/Mono.WebServer2.dll`
4. `mkdir -p ~/tools && curl -sSL -o ~/tools/nuget.exe https://dist.nuget.org/win-x86-commandline/latest/nuget.exe`

## Daily workflow

```bash
bash ~/tools/build-sfa.sh                  # NuGet restore + mcs compile + stage bin/
pgrep -x xsp4 | xargs -r kill              # stop any running server
(nohup xsp4 --port 8080 --nonstop > /tmp/xsp4.log 2>&1 &)   # serve http://localhost:8080
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/    # expect 200
```

What `~/tools/build-sfa.sh` does:

1. `mono ~/tools/nuget.exe restore SimpleFrameworkApp.sln` → `packages/` (14 packages)
2. `mcs -target:library` compiles `App_Start/*.cs`, `Controllers/HomeController.cs`, `Global.asax.cs`, `Properties/AssemblyInfo.cs` against the NuGet DLLs → `bin/SimpleFrameworkApp.dll`
3. Copies the 12 runtime DLLs into `bin/` plus the Roslyn compilers into `bin/roslyn/` — the `system.codedom` DotNetCompilerPlatform provider in `Web.config` uses them at runtime to compile Razor views

## Verification

- Routes: `GET /`, `/Home/About`, `/Home/Contact` → 200 with expected `<h2>` content; static assets → 200; unknown action → 404
- Browser: `cd ~/tools/shots && node shot.js` — loads all three pages, clicks navbar links (Home → About → Contact), asserts a clean console, writes screenshots to `~/evidence/`
- No unit tests or linters exist in this repo; the `mcs` compile is the typecheck

## Gotchas

- `nuget restore` prints `MSBUILD: error MSBUILD0004: Too many project files specified` — non-fatal (NuGet probing the deprecated xbuild shim); restore exits 0 and installs all 14 packages
- MSBuild for net48 does not exist on Linux — do not run `msbuild SimpleFrameworkApp.sln` here; the msbuild build only runs in CI (`windows-latest`)
- `bin/` and `packages/` are gitignored — rebuild with `~/tools/build-sfa.sh` after cleaning or branch switches
- `Web.config` keeps `debug="true"`, so MVC bundles render as unminified individual files (no WebGrease minification at runtime)
- xsp4 must be started from the repo root (the app root is the working directory)
