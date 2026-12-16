# Getting started

Add `Honu.OData.Xpo`, `Honu.OData.EntityFrameworkCore` or both (each brings `Honu.OData.Core`). The packages are
in preview, so `--prerelease` is needed:

```
dotnet add package Honu.OData.Xpo --prerelease
dotnet add package Honu.OData.EntityFrameworkCore --prerelease
```

Then register the services:

```csharp
builder.Services.AddControllers().AddHonuOData(odata => odata
    .AddXpoService("sales", s =>
    {
        s.RoutePrefix = "odata/sales";
        s.ConnectionString = builder.Configuration.GetConnectionString("Sales");
        s.AddEntityTypesFromNamespaceOf<Customer>();     // or AddEntityTypesFromNamespace(assembly, "My.Generated.Xpo")
        s.ConfigureModel = model => model.Action("InitializeDatabase");
    })
    .AddEntityFrameworkService<CrmDbContext>("crm", db => db.UseSqlite(connection), s =>
    {
        s.RoutePrefix = "odata/crm";                     // entity sets = DbSet property names by default
    }));

app.MapControllers();
```

Each service has a name (`"sales"`, `"crm"`), a route prefix and its own model and data store. Equal entity set
names or CLR types shared by several services do not collide.

## Generated models

For generated code whose type names are not known in advance, a service can be registered by namespace:

* XPO: `XpoODataServiceOptions.AddEntityTypesFromNamespace(assembly, "My.Generated.Xpo")`
* EF Core: `EntityFrameworkHonuODataBuilderExtensions.FindDbContextType(assembly, "My.Generated.Ef")` and the
  non-generic `AddEntityFrameworkService(Type, ...)`

The [samples](Samples) use exactly this.

## Database schema

* EF Core: as usual, e.g. `db.Database.EnsureCreated()` or migrations.
* XPO: `XpoODataService.UpdateSchema(uow)` creates/updates the schema of the published classes only and tells
  whether the database was just created.

## Query defaults

`$select $filter $orderby $expand $count` are enabled, `$top` has no limit. Change it with the second argument of
`AddHonuOData`.
