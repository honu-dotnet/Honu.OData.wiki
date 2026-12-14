# Versions and compatibility

| Honu.OData | Microsoft.AspNetCore.OData | .NET | EF Core | DevExpress.Xpo |
|---|---|---|---|---|
| 1.x | 9.x (≥ 9.7.0, < 10) | net10.0+ | ≥ 10.0.16 | ≥ 26.1.7 |

EF Core and XPO have only a lower bound: the app picks the version (XPO must match its other DevExpress packages).

## Versioning

All three packages share one version and are always released together. It is an own SemVer, not tied to the
major of OData, .NET or EF Core / XPO.

* **Major**: a breaking change of the Honu API, a new major of `Microsoft.AspNetCore.OData` (its types are part of
  the public API), dropping a target framework or a supported EF Core / XPO major.
* **Minor**: new features, a new target framework, support of a new EF Core / XPO version.
* **Patch**: fixes.

## Package versions

The version comes from the nearest `v*` git tag (`targets/version.targets`):

| State | Version |
|---|---|
| tag `v1.0.0-preview.1` | `1.0.0-preview.1` |
| N commits after `v1.0.0-preview.1` | `1.0.0-preview.1.N` |
| tag `v1.0.0` | `1.0.0` |
| N commits after `v1.0.0` | `1.0.1-dev.N` |

This holds on `main`, `release*` branches and tag builds. Other branches get
`major.minor.patch.(1000+N)-branch.commit`, so they never collide with official builds.
