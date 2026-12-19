# Expense Splitter

HarmonyOS smart watch app for recording shared expenses. The user creates a trip from a preset type (Weekend Trip, Dinner Out, Taxi Ride and others) with a start date and number of days, then adds expenses: pick one of the fixed payer labels (Orion, Nova, Vega, ...), one or more days, and an amount from a counter. The trip page lists totals per payer; a payer page lists that payer's expenses per day. Trips and payer totals can be deleted. Data lives in a relational store with versioned migrations, wired through a small decorator-based dependency injection registry. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI (plus plain TypeScript for the registry), Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`relationalStore`), Ability Kit (`AbilityStage`), ArkUI |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/myabilitystage/MyAbilityStage.ets` | Module `srcEntry`; builds `MainRegistry` with the application context, destroys it on exit |
| `entry/src/main/ets/di/MainRegistry.ets` | Registers `AppDatabase` → `AppDatabaseImpl` with `@Register` |
| `entry/src/main/ets/registry/ServiceRegistry.ts` | DI container, `@Register` and `@Resolve` decorators, lazy singletons |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, provides `NavPathStack` as `NavPathStack`, maps page name constants |
| `entry/src/main/ets/pages/TripsPage.ets`, `AddTripPage.ets` | Trip list and trip creation |
| `entry/src/main/ets/pages/ExpensesPage.ets`, `AddExpensePage.ets`, `PayerExpensesPage.ets` | Per-trip payer totals, expense entry, per-payer daily list |
| `entry/src/main/ets/viewmodel/` | ViewModels and `datasource/` (`IDataSource` for `LazyForEach`) |
| `entry/src/main/ets/database/RDBBuilder.ets` | Opens `expense_splitter.db`, creates tables at version 0, runs migrations in order up to `dbVersion` |
| `entry/src/main/ets/database/AppDatabaseImpl.ets` | CRUD and aggregation queries, `dbVersion: 3` |
| `entry/src/main/ets/database/migrations/Migrations.ets` | `MIGRATION_1_2` (adds `end_date`), `MIGRATION_2_3` (drops it) |
| `entry/src/main/ets/database/tables/` | `Trips` and `Expenses` schemas |
| `entry/src/main/ets/constants/TripType.ets` | Trip presets and `toTripType` |

## Data model

- `Trips(id, template, start_date, days)` and `Expenses(id, trip_id, payer_name, amount, day)`; `deleteTrip` deletes the trip's expenses explicitly before the trip.
- An expense over several days is divided equally (`amount / days.length`) and added to the payer's existing row for each day.
- Payer labels are a fixed list in `viewmodel/AddExpenseViewModel.ets`; there is no participant table.
- Schema change: bump `dbVersion` in `AppDatabaseImpl.ets` and append a `RDBMigration(from, to, ...)` to `MIGRATIONS`; migrations must be contiguous and start at 1.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (the README names 5.1.0.828).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Resolve services with `@Resolve` instead of constructing `AppDatabaseImpl` directly.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
