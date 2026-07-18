# Dent ETL

SSIS project for loading Dent flat-file extracts into SQL Server. It uses the SSIS project deployment model and deploys as `Dent_ETL`.

## Project Files

| File | Purpose |
|---|---|
| `Dent_ETL.dtproj` | SSIS project definition. |
| `Project.params` | Project-level destination connection parameters; runtime values are intentionally empty. |
| `*.dtsx` | SSIS import packages listed below. |

Generated Visual Studio and build artifacts (`.vs/`, `bin/`, `obj/`, `*.ispac`, `*.dtproj.user`, and `*.database`) are excluded by `.gitignore`.

## Packages

| Package | Purpose |
|---|---|
| `Adjustments` | Adjustment transactions. |
| `BudgetIntraMonth` | Intra-month budget data. |
| `ChargeData1`, `ChargeData2` | Charge data extracts. |
| `DataDictionaryResourceProvider` | Resource/provider data dictionary. |
| `Doctors` | Doctor/provider master data. |
| `EdiInvEob` | EDI invoice and EOB data. |
| `Encounters`, `EncountersWithTime` | Encounter records. |
| `EncStatusLog` | Encounter status history. |
| `Facilities` | Facility master data. |
| `Insurance` | Insurance/payer data. |
| `PatientPayments` | Patient payment transactions. |
| `Patients` | Patient master data. |
| `PaymentDetail` | Payment detail transactions. |
| `RevenueAndVolumeBudget` | Revenue and volume budget data. |
| `Segment1` through `Segment4` | Segment extracts. |
| `SegmentExceptions` | Segment exception records. |
| `UserTable` | User reference data. |

## Runtime Parameters

Configure project parameters through an SSISDB environment or the scheduler. Do not store real runtime values in source control.

| Parameter | Purpose |
|---|---|
| `ServerName` | Destination SQL Server instance. |
| `InitialCatalog` | Destination database name. |
| `UserName` | SQL login user name. |
| `Password` | SQL login password; defined as sensitive and supplied only at runtime. |

Packages accept `p_FilePath` and `p_FileName` for their input file. Most packages concatenate the values directly and therefore require `p_FilePath` to end with a backslash. `BudgetIntraMonth` and `DataDictionaryResourceProvider` add the separator themselves and require no trailing backslash.

Keep input files and local file paths outside the repository.

## Development and Build

1. Open `Dent_ETL.dtproj` in Visual Studio with the SQL Server Integration Services Projects extension installed.
2. Select the appropriate build configuration and build the project.
3. Find the generated bundle at `bin/<Configuration>/Dent_ETL.ispac`.
4. Validate packages with representative, non-production test files before deployment.

The packages use the `MSOLEDBSQL` provider and `DontSaveSensitive` protection. Preserve these security settings when editing the project.

## Deployment

1. Deploy `Dent_ETL.ispac` to the intended SSISDB catalog folder.
2. Create or select an SSISDB environment for Dent.
3. Map `ServerName`, `InitialCatalog`, `UserName`, and `Password` to environment variables.
4. Validate the project in SSISDB before enabling scheduled executions.
5. Confirm execution status and review SSISDB event messages after initial package runs.

## Maintenance Conventions

- Keep each package filename equal to its internal `DTS:ObjectName`.
- Register new packages in `Dent_ETL.dtproj` and include their metadata and parameters.
- Preserve package IDs when modifying existing packages; update version metadata intentionally.
- Avoid hardcoded database names so `InitialCatalog` remains authoritative.

## Security

- Never commit credentials, populated connection strings, production server names, or runtime environment files.
- Never commit source extracts, generated output, logs, or files containing PHI or other sensitive data.
- Keep `Password` sensitive and provide it through the deployment environment or approved secret-management process.
- Review staged changes before every commit to ensure only source definitions and documentation are included.
