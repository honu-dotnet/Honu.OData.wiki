# Endpoints

Every published entity type gets these requests:

| Request | Action |
|---|---|
| `GET Set`, `GET Set/$count`, `GET Set(key)` | query with `$filter $select $expand $orderby $top $skip $count` |
| `GET Set(key)/Navigation` | navigation property (single or collection; EF: server side query) |
| `POST Set` | create (also derived types via `@odata.type`, references via `Nav@odata.bind`) |
| `PATCH Set(key)` / `PUT Set(key)` | update (nested complex values are patched) / replace |
| `DELETE Set(key)` | delete |
| `POST/PUT Set(key)/Nav/$ref`, `DELETE Set(key)/Nav/$ref`, `DELETE Set(key)/Nav(relKey)/$ref` | links (incl. EF many-to-many) |

## Keys

* single: `Set(1)`, `Set('A')`
* composite: `Set(A=1,B=2)` – EF Core only, XPO struct keys are not published

## Request bodies

* `Nav@odata.bind` to an abstract entity type works: the reference is read as a concrete derived type. The body
  itself still needs `@odata.type` for an abstract type.
* An invalid body returns 400 with the reason (e.g. unknown enum member), not only "The input was not valid".
* `$ref` body: `@odata.id` is an absolute URI (`{"@odata.id": "http://host/odata/crm/Tags(1)"}`). A relative one
  (`"Tags(1)"`) is resolved only together with `"@odata.context": "http://host/odata/crm/$metadata#$ref"`, as OData
  JSON requires; without it the request returns 400.

## Limitations

* XPO: reading a collection navigation loads the collection and applies the query in memory.
* Deep insert/update of collections is not supported (use `$ref`).
* No ETag/concurrency support yet.
