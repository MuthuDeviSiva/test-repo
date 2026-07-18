# Freed-Maxick Initiative Tracking ETL

SSIS project for loading the Freed-Maxick Initiative Tracking report into SQL Server. It reads a delimited input file, adds audit columns, loads the raw table, and runs the fact-load procedure. The project uses the SSIS project deployment model and deploys as `Initiative_Tracking_ETL`.

## Project Files

| File | Purpose |
|---|---|
| `Initiative_Tracking_ETL.dtproj` | SSIS project definition. |
| `Initiative_Tracking.dtsx` | Entry-point package for the Initiative Tracking import. |
| `Project.params` | Project-level destination connection parameters; runtime values are intentionally empty. |

Generated Visual Studio and build artifacts (`.vs/`, `bin/`, `obj/`, `*.ispac`, `*.dtproj.user`, and `*.database`) are excluded by `.gitignore`.

## Package Flow

1. Truncate `[load].[InitiativeTracking]`.
2. Read the delimited source through the flat-file connection.
3. Add the `FileName` and `DateInserted` audit columns.
4. Load `[load].[InitiativeTracking]` using the OLE DB fast-load destination.
5. Execute `[dbo].[uspFactInitiativeTracking]`.

## Runtime Parameters

Configure project parameters through an SSISDB environment or the scheduler. Do not store real runtime values in source control.

| Parameter | Purpose |
|---|---|
| `ServerName` | Destination SQL Server instance. |
| `InitialCatalog` | Destination database name. |
| `UserName` | SQL login user name. |
| `Password` | SQL login password; defined as sensitive and supplied only at runtime. |

The package also accepts these execution parameters:

| Parameter | Purpose |
|---|---|
| `p_FilePath` | Folder or share containing the input file. It must end with a backslash because the path and filename are concatenated directly. |
| `p_FileName` | Name of the Initiative Tracking input file. |

Keep input files and local file paths outside the repository.

## Development and Build

1. Open `Initiative_Tracking_ETL.dtproj` in Visual Studio with the SQL Server Integration Services Projects extension installed.
2. Ensure the installed tooling supports the project's `SQLServer2025` target.
3. Select the appropriate build configuration and build the project.
4. Find the generated bundle at `bin/<Configuration>/Initiative_Tracking_ETL.ispac`.
5. Validate the package with representative, non-production test data before deployment.

The destination connection uses `MSOLEDBSQL`, project parameter expressions, and `DontSaveSensitive` protection. Preserve these security settings when editing the project.

## Deployment and Execution

1. Deploy `Initiative_Tracking_ETL.ispac` to `/SSISDB/freed-maxick/Initiative_Tracking_ETL`.
2. Create or select an SSISDB environment for Freed-Maxick.
3. Map `ServerName`, `InitialCatalog`, `UserName`, and `Password` to environment variables.
4. Supply `p_FilePath` and `p_FileName` for each execution.
5. Validate the project in SSISDB before enabling scheduled executions.
6. Use synchronized execution when downstream archive or cleanup steps depend on package success.
7. Confirm execution status and review SSISDB event messages after initial runs.

## Security

- Never commit credentials, populated connection strings, production server names, or runtime environment files.
- Never commit source extracts, generated output, logs, or files containing PHI or other sensitive data.
- Keep `Password` sensitive and provide it through the deployment environment or approved secret-management process.
- Review staged changes before every commit to ensure only source definitions and documentation are included.
