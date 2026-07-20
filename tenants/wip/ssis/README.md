# WIP ETL SSIS Project

This directory contains the SSIS project for loading WIP and Budget flat-file extracts into the WIP SQL database. The project uses the SSIS project deployment model and targets SQL Server 2022.

## Project Contents

| Path | Purpose |
| --- | --- |
| `WIP_ETL.slnx` | Visual Studio solution file. |
| `WIP_ETL.dtproj` | SSIS project definition. |
| `Project.params` | Project-level connection parameters. |
| `WIP.dtsx` | Loads the WIP source file into `raw.WIP`, then runs staging, dimension, and fact load procedures. |
| `Budget.dtsx` | Loads the Budget source file into `raw.Budget`, then runs staging, dimension, and fact load procedures. |
| `WIP_ETL.database` | Database reference metadata used by the SSIS project. |
| `bin/Development/*.ispac` | Build output package for deployment. |
| `obj/Development/` | Intermediate build artifacts. |

## Requirements

- Visual Studio with SQL Server Integration Services Projects installed.
- SQL Server Data Tools / SSIS tooling compatible with SQL Server 2022.
- Access to the target SQL database.
- Source flat files available on the machine or share where the package runs.

## Configuration

The project uses these project parameters:

| Parameter | Description |
| --- | --- |
| `ServerName` | SQL Server host and port. The checked-in default is a `CHANGE_ME` placeholder. |
| `UserName` | SQL login user name. The checked-in default is a `CHANGE_ME` placeholder. |
| `Password` | Sensitive SQL login password. This is marked sensitive and is not stored in source control. |
| `InitialCatalog` | Target database name. The checked-in default is `WIP`. |

Each package also has package-level file parameters:

| Package | Parameters |
| --- | --- |
| `WIP.dtsx` | `p_FilePath`, `p_FileName` |
| `Budget.dtsx` | `p_FilePath`, `p_FileName` |

Set these values before local execution or through SSIS Catalog environment variables before deployment.

## Source Files

### WIP

`WIP.dtsx` reads a comma-delimited text file with quoted text fields. The flat-file schema includes WIP, client, staff, service, narrative, task, realization, and scope-related columns. The data flow loads into:

```sql
[raw].[WIP]
```

After the raw load, the package runs SQL tasks for staging, dimension, and fact population.

### Budget

`Budget.dtsx` reads a pipe-delimited text file with quoted text fields. The flat-file schema includes:

- `Client Name`
- `Name`
- `Total Budgeted Hours`
- `Column6`

The data flow loads into:

```sql
[raw].[Budget]
```

After the raw load, the package runs SQL tasks for staging, dimension, and fact population.

## Local Development

1. Open `WIP_ETL.slnx` in Visual Studio.
2. Confirm the project configuration is `Development`.
3. Update project parameters for the target database.
4. Update the package file path and file name parameters for the package you want to run.
5. Run `WIP.dtsx` or `Budget.dtsx` from Visual Studio.

The project protection level is `DontSaveSensitive`, so sensitive values must be supplied through local debug settings, SSIS Catalog environments, or another secure runtime configuration.

## Build

Build the SSIS project in Visual Studio. The deployable `.ispac` file is written under:

```text
bin/Development/
```

## Deployment

Deploy the generated `.ispac` to the SSIS Catalog. Configure environment variables or parameter overrides for:

- `ServerName`
- `UserName`
- `Password`
- `InitialCatalog`
- package-level source file path and file name parameters

Validate that the package execution account can read the configured source file location and connect to the target database.

## Notes

- Do not commit real passwords or other sensitive runtime values.
- Keep source file schemas in sync with the flat-file connection managers in each package.
- If stored procedure names or target table schemas change in the database, update the package SQL tasks and destination mappings together.
