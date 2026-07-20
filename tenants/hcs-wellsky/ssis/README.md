# HCS WellSky ETL SSIS Project

SSIS project for the HCS WellSky ETL package set.

Project name:

```text
HCS_WellSky_ETL
```

SSISDB deployment path:

```text
/SSISDB/hcs-wellsky/HCS_WellSky_ETL
```

## Project Contents

- `HCS_WellSky_ETL.slnx` - Visual Studio solution file.
- `HCS_WellSky_ETL.dtproj` - SSIS project file.
- `Project.params` - project-level deployment parameters.
- `*.dtsx` - package files.
- `HCS_WellSky_ETL_IMPLEMENTATION_PROMPT.md` - standalone implementation prompt/history-safe requirements.

Current packages:

- `Admissions_Report.dtsx`
- `Frequency_Manager_Report.dtsx`
- `Marketing_Report.dtsx`
- `Open_OASIS_Report.dtsx`
- `Past_Due_Visits_Report.dtsx`
- `Patient_Roster.dtsx`
- `Population_View_Report.dtsx`
- `Schedule_Report.dtsx`
- `Visit_Exception_Report.dtsx`

Each package file name should match the package root `DTS:ObjectName`.

## Parameters

Project-level database parameters are defined in `Project.params`:

- `ServerName`
- `UserName`
- `Password`
- `InitialCatalog`

Parameter values are intentionally empty in source control. `Password` is sensitive and must be supplied by deployment/runtime configuration.

Each package defines package-level file parameters:

- `p_FileName`
- `p_FilePath`

These values are also intentionally empty in source control. Package variables derive from them:

- `User::FileName` from `@[$Package::p_FileName]`
- `User::FileLocation` from `@[$Package::p_FilePath]`

Flat-file connection managers use:

```text
@[User::FileLocation]+ @[User::FileName]
```

## Connection Setup

The destination OLE DB connection manager is named:

```text
DestinationConnectionOLEDB
```

It should use project parameter expressions for:

- `ServerName`
- `UserName`
- `Password`
- `InitialCatalog`

Do not hardcode server names, usernames, passwords, database names, file paths, or sample file names in source files.

## Security Rules

The project is prepared for source control with no environment-specific values committed.

Do not commit:

- credentials
- database endpoints
- file-share paths
- sample data files
- generated deployment bundles
- Visual Studio user/designer artifacts

The `.gitignore` excludes build outputs and local artifacts such as:

- `bin/`
- `obj/`
- `*.ispac`
- `*.dtproj.user`
- `*.database`
- `.vs/`
- `*.log`

## Validation

Validate package XML and project XML before deployment.

Recommended checks:

```powershell
# Parse source XML files
$files = @(Get-ChildItem -File -Filter '*.dtsx') + `
  @(Get-Item .\HCS_WellSky_ETL.dtproj) + `
  @(Get-Item .\Project.params) + `
  @(Get-Item .\HCS_WellSky_ETL.slnx)

foreach ($file in $files) {
  [xml]$x = Get-Content -LiteralPath $file.FullName -Raw
}
```

Run package validation with `DTExec.exe` for every package:

```powershell
$dtexec = Get-ChildItem -LiteralPath 'C:\Program Files\Microsoft SQL Server' `
  -Recurse -Filter DTExec.exe -ErrorAction SilentlyContinue |
  Sort-Object FullName -Descending |
  Select-Object -First 1 -ExpandProperty FullName

foreach ($pkg in Get-ChildItem -File -Filter '*.dtsx' | Sort-Object Name) {
  & $dtexec /File $pkg.FullName /Validate /Reporting N
}
```

Expected result:

- every package returns exit code `0`

Build the project in Visual Studio:

```powershell
& 'C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\devenv.exe' `
  'C:\withum-hbam-etl-platform\tenants\hcs-wellsky\ssis\HCS_WellSky_ETL.dtproj' `
  /Build Development `
  /Out 'C:\withum-hbam-etl-platform\tenants\hcs-wellsky\ssis\vs-build.log'
```

Expected result:

```text
Build: 1 succeeded or up-to-date, 0 failed, 0 skipped
```

## Visual Studio Generated Files

Visual Studio may recreate numbered `.database` files such as:

```text
HCS_WellSky_ETL 1.database
```

It may also temporarily rewrite the `.dtproj` database reference to that generated file.

Before committing, restore the project reference to:

```xml
<Name>HCS_WellSky_ETL.database</Name>
<FullPath>HCS_WellSky_ETL.database</FullPath>
```

Then remove generated `.database` files from the project root. They are ignored by `.gitignore` and are not source-of-truth files.

## Known Pitfalls

- Do not add a custom property named `ValidateExternalMetadata`; SSIS already has this as a stock property.
- Use the stock OLE DB Destination component attribute:

```xml
validateExternalMetadata="False"
```

- Project parameters must have unique non-empty `ID` values. Blank IDs can cause Visual Studio to fail with duplicate component-name errors.
- Keep package parameter defaults and derived variable stored values empty in source.
- Preserve package `DTSID` and `VersionGUID` values unless a deliberate package recreation is required.
