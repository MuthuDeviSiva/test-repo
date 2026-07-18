# Acadiana ETL

SSIS project for importing Acadiana operational and financial files into SQL Server. The project uses the SSIS project deployment model and is deployed as `Trial_Balance_File_Import`.

## Project Files

| File | Purpose |
|---|---|
| `Trial_Balance_File_Import.dtproj` | SSIS project definition. |
| `Project.params` | Project-level destination connection parameters; runtime values are intentionally empty. |
| `Discharges.dtsx` | Imports discharge data. |
| `Referrals.dtsx` | Imports referral data. |
| `Trial_Balance.dtsx` | Imports trial balance data. |
| `xx_ACLT.dtsx` | Imports the ACLT source extract. |
| `xx_hoa.dtsx` | Imports the HOA source extract. |
| `xx_pmoa.dtsx` | Imports the PMOA source extract. |

Generated Visual Studio and build artifacts (`.vs/`, `bin/`, `obj/`, `*.ispac`, `*.dtproj.user`, and `*.database`) are excluded by `.gitignore`.

## Runtime Parameters

Configure these project parameters through an SSISDB environment or the scheduler. Do not store real runtime values in source control.

| Parameter | Purpose |
|---|---|
| `ServerName` | Destination SQL Server instance. |
| `InitialCatalog` | Destination database name. |
| `UserName` | SQL login user name. |
| `Password` | SQL login password; defined as sensitive and supplied only at runtime. |

Packages also require their configured source file connection values at execution time. Keep input files and local file paths outside the repository.

## Development and Build

1. Open `Trial_Balance_File_Import.dtproj` in Visual Studio with the SQL Server Integration Services Projects extension installed.
2. Select the appropriate build configuration and build the project.
3. Find the generated deployment bundle under `bin/<Configuration>/Trial_Balance_File_Import.ispac`.
4. Validate packages with representative, non-production test files before deployment.

The project targets SSIS product version `17.0.1016.0`, uses `MSOLEDBSQL`, and has `ProtectionLevel` set to `DontSaveSensitive`.

## Deployment

1. Deploy the generated `.ispac` to the intended SSISDB catalog folder.
2. Create or select an SSISDB environment for Acadiana.
3. Map `ServerName`, `InitialCatalog`, `UserName`, and `Password` to environment variables.
4. Validate the project in SSISDB before enabling scheduled executions.
5. Confirm execution status and review SSISDB event messages after each initial package run.

## Security

- Never commit credentials, populated connection strings, production server names, or runtime environment files.
- Never commit source extracts, generated output, logs, or files containing PHI or other sensitive data.
- Keep `Password` sensitive and provide it through the deployment environment or approved secret-management process.
- Review staged changes before every commit to ensure only source definitions and documentation are included.
