# HCN ETL

SSIS project for loading HCN transaction extracts into SQL Server and running the downstream dimensional and fact processing. It uses the SSIS project deployment model and deploys as `HCN_ETL`.

## Project Files

| File | Purpose |
|---|---|
| `HCN_ETL.dtproj` | SSIS project definition. |
| `Transactions.dtsx` | Entry-point package for the transaction import and downstream processing. |
| `Project.params` | Project-level destination connection parameters; runtime values are intentionally empty. |

Generated Visual Studio and build artifacts (`.vs/`, `bin/`, `obj/`, `*.ispac`, `*.dtproj.user`, and `*.database`) are excluded by `.gitignore`.

## Package Flow

The `Transactions` package loads the runtime flat-file extract and coordinates the raw, staging, dimension, and fact processing. Its SQL steps include:

1. Truncate the raw transaction load tables.
2. Load the transaction extract through the data flow.
3. Execute `dbo.uspRawTransactionsNewtoRawTransactions`.
4. Execute `dbo.uspDimFileName`.
5. Execute `dbo.uspLoadTransactions_NEW`.
6. Execute `dbo.uspStgTransactions`.
7. Execute `dbo.uspFactTransactions`.

## Runtime Parameters

Configure project parameters through an SSISDB environment or the scheduler. Do not store real runtime values in source control.

| Parameter | Purpose |
|---|---|
| `ServerName` | Destination SQL Server instance. |
| `InitialCatalog` | Destination database name. |
| `UserName` | SQL login user name. |
| `Password` | SQL login password; defined as sensitive and supplied only at runtime. |

The package also accepts `p_FilePath` and `p_FileName` for the transaction input file. Keep input files and local file paths outside the repository.

## Development and Build

1. Open `HCN_ETL.dtproj` in Visual Studio with the SQL Server Integration Services Projects extension installed.
2. Ensure the installed tooling supports the project's `SQLServer2025` target.
3. Select the appropriate build configuration and build the project.
4. Find the generated bundle at `bin/<Configuration>/HCN_ETL.ispac`.
5. Validate the package with representative, non-production test data before deployment.

The destination connection uses `MSOLEDBSQL`, project parameter expressions, and `DontSaveSensitive` protection. Preserve these security settings when editing the project.

## Deployment and Execution

1. Deploy `HCN_ETL.ispac` to the intended SSISDB catalog folder.
2. Create or select an SSISDB environment for HCN.
3. Map `ServerName`, `InitialCatalog`, `UserName`, and `Password` to environment variables.
4. Supply `p_FilePath` and `p_FileName` for each execution.
5. Validate the project in SSISDB before enabling scheduled executions.
6. Confirm execution status and review SSISDB event messages after initial runs.

## Security

- Never commit credentials, populated connection strings, production server names, or runtime environment files.
- Never commit source extracts, generated output, logs, or files containing PHI or other sensitive data.
- Keep `Password` sensitive and provide it through the deployment environment or approved secret-management process.
- Review staged changes before every commit to ensure only source definitions and documentation are included.
