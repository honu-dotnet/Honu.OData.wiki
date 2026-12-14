# How it works

## Model

The provider builds the EDM from its own metadata.

* **XPO**: persistent classes with one public key, inheritance, enums, references, collections, persistent aliases.
  `[Nullable(false)]` on strings/binaries makes the property required. XPO infrastructure (Session, ClassInfo,
  GCRecord, OptimisticLockField, ...) is never published.
* **EF Core**: entity types with a non-shadow primary key, TPH/TPT/TPC inheritance, owned types and complex
  properties as EDM complex types, navigations and skip navigations. Foreign keys with a CLR property are published
  (hide them with `PropertyFilter`); shadow, indexer, keyless and property bag types are not published.

## Controllers and routing

* `HonuODataControllerFeatureProvider` adds the provider's closed generic controller for every published type
  without a hand written controller.
* `HonuODataRoutingConvention` routes controllers by entity type and route prefix, not by controller name,
  so equal entity set names or shared CLR types in several models do not collide or leak between prefixes.
* `ODataEntityController<TEntity>` (Core) handles OData; keys are read from the OData path. Providers implement
  the data access (`CreateQuery`, `FindAsync`, `CreateEntity`, `SaveChangesAsync`, links, ...).
* The controller resolves its service from the request's route prefix.

## Request bodies

`HonuODataResourceDeserializer` reads the bodies.

* XPO classes need no parameterless constructor and no `XpoDefault.Session`: values are deserialized into an emitted
  subclass in a detached session and copied to the object of the request's unit of work.
* References to abstract entity types and error messages: see [Endpoints](Endpoints#request-bodies).
