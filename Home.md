# Honu.OData wiki

Honu.OData publishes **DevExpress XPO** and **Entity Framework Core** models as generic OData v4 endpoints on
`Microsoft.AspNetCore.OData` 9.x. One ASP.NET Core app can host several OData services of any provider, each
with its own EDM model, data store and route prefix.

| Package | Content |
|---|---|
| `Honu.OData.Core` | generic entity controller, routing, service registry, `AddHonuOData`, `ODataContract` |
| `Honu.OData.Xpo` | XPO provider: `AddXpoService`, `XpoODataController<T>`, model builder from `XPDictionary` |
| `Honu.OData.EntityFrameworkCore` | EF Core provider: `AddEntityFrameworkService<TContext>`, `EntityFrameworkODataController<T>`, model builder from `IModel` |

## Pages

- [Getting started](Getting-Started): register services, publish generated models by namespace.
- [Endpoints](Endpoints): requests served for every published entity type, keys.
- [Customization](Customization): hand written controllers, options of the services.
- [Contracts](Contracts): check that client types still fit the service model.
- [How it works](How-It-Works): model building, routing, request bodies.
- [Samples](Samples): the EF Core and XPO sample applications.
- [Versions and compatibility](Versions-And-Compatibility): supported versions, versioning rules.
- [Development](Development): repository layout, tests, building and releasing.
