# Customization

## Hand written controller for one type

```csharp
public class CompanyController : EntityFrameworkODataController<Company>   // or XpoODataController<Customer>
{
    protected override Task OnCreatingAsync(Company entity, CancellationToken cancellationToken) { ... }
}
```

Override `CreateQuery`, `OnCreatingAsync`, `OnUpdatingAsync`, `OnDeletingAsync`, `ApplyDeltaAsync`, ...
The controller serves every service that publishes the type; `Service.Name` tells which one is handling the request.
Types without a hand written controller get the provider's generic controller.

## Own generic base for all types of a service

```csharp
s.GenericControllerType = typeof(MyController<>);
```

## Service options

| Provider | Options |
|---|---|
| all | `EntitySetNameResolver`, `ConfigureModel`, `ConfigureRouteServices`, `Namespace`, `ContainerName` |
| XPO | `ClassFilter`, `MemberFilter`, `DataLayerFactory` |
| EF Core | `EntityTypeFilter`, `PropertyFilter`, `RegisterDbContext` |

## Services in controllers

* XPO: data layer and unit of work are keyed DI services: `[FromKeyedServices("sales")] UnitOfWork uow`.
* EF Core: the `DbContext` is registered by `AddDbContext` (or by the app with `RegisterDbContext = false`).
