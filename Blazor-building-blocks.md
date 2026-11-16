# Blazor building blocks

Four packages hold what every Blazor Server application on PostgreSQL would otherwise copy, extracted from an application
that had grown the most evolved version of nearly everything. They are opinionated and still in preview.

| Package | Holds |
| --- | --- |
| `Istarnova.EfCore` | `BaseEntity` and `BaseEntityConfiguration` (audit columns, `now()` defaults, the `CreatedOn` index), `SeedableBaseEntityConfiguration`, `AuditStamper`, property and model extensions (`HasStringToEnumConversion`, `HasDecimalColumn`, `HasJsonColumn`, `HasCustomDbFunction`), UTC value converters, `ApplyEdit`, the repository contracts (`IRepository`, `IQueryableRepository`, `ISearchQueryableRepository`, ...) and `RepositoryLogger` (EventIds 2000 to 2079) |
| `Istarnova.Blazor` | `ObservableState`, `AuthenticationCircuitHandler<TState>` with `AddCircuitUserState`, `UserFacingError`, `IRefreshableList`, `ComponentLogger` (6010 to 6022) |
| `Istarnova.Blazor.FluentUI` | `LocalizedDataGrid`, `LocalizedSearchableDataGrid`, `LocalizedPaginator`, `CrudPage`, `PageScaffold`, `NavMenu`, `PageErrorBoundary`, `IstarnovaFluentLocalizer`, `AddIstarnovaFluentUI`, `IstarnovaComponentBase`, `FluentDialogBaseComponent`, `CrudComponentBase` and the dialog result family |
| `Istarnova.AspNetCore` | Service defaults (OpenTelemetry, health checks), `SecurityHeaders`, `TrustedProxyNetworks` with `AddTrustedForwardedHeaders`, `SignInRateLimiting`, `UseSupportedCultures`, `AddIstarnovaNLog` |

The library gives hooks, not switches, for what only an application has: a `SeedDate` override for seeded rows, an
`ApplicationErrorMessage` for its own exceptions, `OnEntitySavedAsync` on the dialog base, `OnAuthenticationAsync` on the circuit
handler, `ReevaluateOn` on the menu, `Actions` on the error boundary, `TitleSuffix` on the page frame. An application's own log
messages start at EventId 2080 (repositories) and 6100 (UI).

Things that cost time when they were found:

- **Package versions.** EF Core, FluentUI and NLog.Web are pinned in these packages; an application that pins a lower one
  fails with `NU1605`.
- **A raw `FluentDataGrid`** draws its menus, its empty message and its paginator in English whatever the session speaks; use
  `LocalizedDataGrid`.
- **A Razor `@using` that is missing** turns a component into an unknown HTML element: no error, only the warning RZ10012.
- **Resources** of the library are neutral cultures (`de`, `ja`); a satellite named `ja-JP` is not found for `ja`.
- **Health endpoints** behind a fallback policy that requires a user need `MapDefaultEndpoints(allowAnonymous: true)`.
