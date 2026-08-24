# Codebase Map

| Directory | Purpose |
|---|---|
| `App_Start` | MVC startup configuration — bundling (`BundleConfig`), global filters (`FilterConfig`), routes (`RouteConfig`) |
| `Controllers` | MVC controllers — `HomeController` (Index, About, Contact) |
| `Views` | Razor views — `Home/` (Index, About, Contact), `Shared/` (_Layout, Error), `Web.config`, `_ViewStart.cshtml` |
| `Content` | Stylesheets — Bootstrap 3.4.1 (+ maps, theme) and site CSS |
| `Scripts` | Client-side JavaScript — jQuery 3.4.1, Bootstrap, Modernizr, jQuery Validate (+ unobtrusive) |
| `fonts` | Bootstrap glyphicon font files |
| `Properties` | Assembly metadata (`AssemblyInfo.cs`) and publish profiles |
| `.github/workflows` | CI — `build.yml`: NuGet restore + MSBuild on `windows-latest`, folder publish, Azure WebApp deploy |
| `.obvious` | Autobuild guidance — this contract (`obvious.md`, `config.yml`, `skills/local-dev/SKILL.md`) |

Root files: `SimpleFrameworkApp.sln` / `SimpleFrameworkApp.csproj` (single net48 web project), `packages.config` (14 NuGet packages), `Web.config` (+ Debug/Release transforms), `Global.asax`, `README.md`.
