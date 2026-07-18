# Acadiana Financial ETL

SSIS project for loading the Acadiana Financial Earning Report file into SQL Server and running the related database processing. It uses the SSIS project deployment model and deploys as `Acadiana_Financial_ETL`.

## Project Files

| File | Purpose |
|---|---|
| `Acadiana_Financial_ETL.dtproj` | SSIS project definition. |
| `Earning_Report.dtsx` | Entry-point package for the Earning Report import and follow-up processing. |
| `Project.params` | Project-level destination connection parameters; runtime values are intentionally empty. |

Generated Visual Studio and build artifacts (`.vs/`, `bin/`, `obj/`, `*.ispac`, `*.dtproj.user`, and `*.database`) are excluded by `.gitignore`.

## Runtime Parameters

Configure project parameters through an SSISDB environment or the scheduler. Do not store real runtime values in source control.

| Parameter | Purpose |
|---|---|
| `ServerName` | Destination SQL Server instance. |
| `InitialCatalog` | Destination database name. |
| `UserName` | SQL login user name. |
| `Password` | SQL login password; defined as sensitive and supplied only at runtime. |

The `Earning_Report` package also accepts these execution parameters:

| Parameter | Purpose |
|---|---|
| `p_FilePath` | Folder or share containing the input file. Do not include a trailing backslash. |
| `p_FileName` | Name of the Earning Report input file. |

Keep input files and local file paths outside the repository.

## Development and Build

1. Open `Acadiana_Financial_ETL.dtproj` in Visual Studio with the SQL Server Integration Services Projects extension installed.
2. Select the appropriate build configuration and build the project.
3. Find the generated bundle at `bin/<Configuration>/Acadiana_Financial_ETL.ispac`.
4. Validate the package with representative, non-production test data before deployment.

The project uses the `MSOLEDBSQL` provider and `DontSaveSensitive` protection. Preserve these security settings when editing the package.

## Deployment and Execution

1. Deploy the generated `.ispac` to the intended SSISDB catalog folder.
2. Create or select an SSISDB environment for Acadiana Financial.
3. Map `ServerName`, `InitialCatalog`, `UserName`, and `Password` to environment variables.
4. Supply `p_FilePath` and `p_FileName` for each execution.
5. Validate the project in SSISDB before enabling scheduled executions.
6. Use synchronized execution when downstream archive or cleanup steps depend on package success.
7. Confirm the execution status and review SSISDB event messages after initial runs.

## Security

- Never commit credentials, populated connection strings, production server names, or runtime environment files.
- Never commit source extracts, generated output, logs, or files containing PHI or other sensitive data.
- Keep `Password` sensitive and provide it through the deployment environment or approved secret-management process.
- Review staged changes before every commit to ensure only source definitions and documentation are included.
