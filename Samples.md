# Samples

Two sample applications (.NET 11), one per provider, publish two versions of a generated model (e.g. by
[Honu.EntityBlueprint](https://github.com/honu-dotnet/Honu.EntityBlueprint/wiki), `samples/crm.v1.blueprint.yaml` and `samples/crm.v2.blueprint.yaml`, a minimal CRM):

| Project | URL |
|---|---|
| `samples/Honu.OData.Sample.EfCore` | `http://localhost:5000` |
| `samples/Honu.OData.Sample.Xpo` | `http://localhost:5001` |

In each, every version has its own namespace, database and OData service:

| Folder | Service | Route | Connection string |
|---|---|---|---|
| `Models/V1` | `v1` | `odata/v1` | `V1` (default SQLite `v1.db`) |
| `Models/V2` | `v2` | `odata/v2` | `V2` (default SQLite `v2.db`) |

* The folders hold only generated code (`MODELHERE` describes it). The namespace of each version is in
  `appsettings.json` (`Models:V1:Namespace`), so a regenerated model needs no change in the code.
  A version without a model is skipped.
* **EF Core**: the (single) DbContext of the namespace is published; it needs a constructor accepting
  `DbContextOptions<TContext>`. Entity sets are named by its `DbSet` properties.
* **XPO**: every persistent class of the namespace is published (`[NonPersistent]` classes excluded), entity sets
  are named by the classes. The schema of exactly these classes is created/updated at startup.
* `Data/V1DatabaseInitializer.cs`, `Data/V2DatabaseInitializer.cs` – initial data, not overwritten by the generator.
  Called at startup after `EnsureCreated` (EF Core) or `XpoODataService.UpdateSchema` (XPO) with `databaseCreated`
  = the database was just created.

After a model changes, delete the sample's `v1.db` / `v2.db`: an existing database is not recreated.
