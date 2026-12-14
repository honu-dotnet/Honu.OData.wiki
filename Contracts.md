# Contracts: client types vs. the service model

When the client (e.g. a mobile app) uses its own POCOs generated from the same model as the server entities,
`ODataContract` checks in a unit test that they still fit together:

```csharp
// client POCOs against a service model (from the registry, or $metadata of a deployed service)
var model = app.Services.GetRequiredService<HonuODataServiceRegistry>().GetByName("crm").Model;
// var model = ODataContract.ParseMetadata(await http.GetStringAsync("https://host/odata/crm/$metadata"));
ODataContract.AssertCompatible(model, ODataContract.TypesInNamespaceOf<Mobile.Customer>());

// a service model against an expected one (e.g. a $metadata snapshot of the released version)
ODataContract.AssertSameModel(ODataContract.ParseMetadata(File.ReadAllText("sales.v1.xml")), salesService.Model);
```

* Types are matched by name (namespaces are ignored), properties by name; resolvers and `IgnoreProperty` are configurable.
* **Errors**: unknown type or property, type mismatch (`int` vs `Edm.Decimal`), nullable model property on a non-nullable
  value type, missing key, missing enum member, different base type (polymorphic `@odata.type` results).
* **Warnings**: server property missing in the client (value lost), `DateTime` for `Edm.DateTimeOffset`, read-only
  property, enum member unknown to the server. `TreatWarningsAsErrors` and `RequireAllModelTypes` make it strict.
* `Compare` / `CompareModels` return the list of differences instead of throwing.
