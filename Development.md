# Development

## Repository layout

| Folder | Content |
|---|---|
| `src/Honu.OData.Core`, `src/Honu.OData.Xpo`, `src/Honu.OData.EntityFrameworkCore` | the packages (net10.0) |
| `samples/` | [samples](Samples) (net11.0) |
| `tests/Honu.OData.Tests` | tests (net11.0, xunit.v3) |
| `targets/` | shared build logic: package metadata, version from git |

Build: `dotnet build Honu.OData.slnx`. The .NET 11 SDK is needed (samples and tests target net11.0).

## Tests

`dotnet test --solution Honu.OData.slnx` (Microsoft.Testing.Platform, see `global.json`). The tests have their
own models and test host (`TestApp`), independent of the samples:

* `SalesServiceTests` – an XPO and an EF Core sales model (`Models/Xpo`, `Models/EfCore`), the same scenarios on both
* `ODataContractTests` + `Client/` – a mobile POCO model (and a drifted one) checked against the services
* `SampleTests` – each sample starts with its generated models and serves every entity set
* `Features/` – provider specifics: EF owned types, composite keys, many-to-many, hand written controller;
  XPO shared CLR type in two services, `XPObject` keys

## CI and releases

GitHub Actions (`.github/workflows`):

* `ci.yml` – builds, tests and packs every push and pull request. A `v*` tag additionally pushes the packages to
  GitHub Packages, creates a GitHub release and stages them on nuget.org.
* `publish.yml` – manual: publishes a snapshot of the current branch to GitHub Packages and as a GitHub prerelease.
* `build.yml` – the shared build used by both.

Release: push a `v*` tag (see [Versions and compatibility](Versions-And-Compatibility#package-versions)) → try the
packages from GitHub Packages → promote them on nuget.org (Manage packages → staged).
