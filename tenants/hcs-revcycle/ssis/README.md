# HCS Rev Cycle — SSIS ETL

SSIS project (`HCS_RevCycle`) that loads HCS revenue-cycle source extracts (flat files) into the `HCS` SQL database for the `hcs-revcycle` tenant. Packages follow a parameterized, SSISDB-ready pattern.

## Project layout

| Item | File |
|---|---|
| Solution | [HCS_RevCycle.slnx](HCS_RevCycle.slnx) |
| Project | [HCS_RevCycle.dtproj](HCS_RevCycle.dtproj) |
| Project parameters | [Project.params](Project.params) |
| Packages | `*.dtsx` (see below) |

Build output (`bin/`, `obj/`, `*.ispac`) and designer/user state (`*.dtproj.user`, `*.database`, `.vs/`) are git-ignored — see [.gitignore](.gitignore).

## Naming convention

Packages are named `Tenant_SubjectArea.dtsx` (PascalCase, qualifier tokens folded in). The internal `DTS:ObjectName` matches the file name. Full standard: [FILE_NAMING_CHANGES.md](FILE_NAMING_CHANGES.md).

## Packages

Grouped by source/tenant prefix (34 total):

- **Extended** — `Extended_485`, `Extended_ArAging`, `Extended_ArAgingNewFormat`, `Extended_BillingRegister`, `Extended_BillingRegisterNewFormat`, `Extended_BillingRegisterEpisodicNewFormat`, `Extended_BillingVer`, `Extended_BillingVerNewFormat`, `Extended_BillingVerEpisodicNewFormat`, `Extended_WorkfileImport`
- **Girling** — `Girling_485`, `Girling_ArAging`, `Girling_BillingRegister`, `Girling_BillingRegisterEpisodic`, `Girling_BillingVer`, `Girling_BillingVerEpisodic`, `Girling_WaystarDenials`, `Girling_WorkfileImport`
- **Pinnacle** — `Pinnacle_ArAging`, `Pinnacle_ArDetail`, `Pinnacle_InovalonDenials`, `Pinnacle_ManagedCareGrossMarginRetired`, `Pinnacle_ManagedCareMcDef`, `Pinnacle_ManagedCareScheduleMaster`, `Pinnacle_UnbilledEpisodic`, `Pinnacle_UnbilledPpsPricer`, `Pinnacle_WorkfileImport`
- **Preferred** — `Preferred_WorkfileImport`
- **HCS** — `HCS_BillerSplit`
- **Bulk loaders** — `Bulkload_EntryDateReport`, `BulkWorkfileload`, `BulkWorkfileload_Girling`, `BulkWorkfileload_Pinnacle`, `BulkWorkfileload_Preferred`

## Parameters

Values are supplied at deploy/run time — the repository copy carries no live values.

**Project parameters** (database connection): `ServerName`, `UserName`, `Password` (sensitive), `InitialCatalog`.

**Package parameters** (file-driven loads): `p_FilePath` (folder/share path), `p_FileName` (runtime file name). Flat file connection strings are empty in source and set at runtime by the expression `@[User::FilePath]+ @[User::FileName]`.

## Build & deploy

1. Open [HCS_RevCycle.slnx](HCS_RevCycle.slnx) in Visual Studio (SSDT).
2. Build to produce `bin/Development/HCS_RevCycle.ispac`.
3. Deploy to SSISDB at `/SSISDB/hcs-revcycle/HCS_RevCycle`.
4. Provide the connection project parameters and per-execution `p_FilePath` / `p_FileName` via an SSISDB environment or the scheduler.

Packages have `DTS:DelayValidation="True"` on every executable so the designer opens without a live database connection.

## Documentation

- [ssis-migration-checklist 2.md](ssis-migration-checklist%202.md) — reusable team checklist for migrating SSIS projects.
- [FILE_NAMING_CHANGES.md](FILE_NAMING_CHANGES.md) — SSIS naming-convention standard.
- [GIT_SECURITY_AUDIT.md](GIT_SECURITY_AUDIT.md) — source-control sanitization / HIPAA compliance review.
- [employee-roster-migration-summary.md](employee-roster-migration-summary.md) — example project migration summary.

## Source control & security

- No credentials, endpoints, or data file paths are committed; connection strings and file paths are blank in source and supplied via parameters.
- Do not copy resolved values from `obj/` into the project root.
- Rotate any credential exposed during troubleshooting; enable secret scanning / push protection on the remote.
