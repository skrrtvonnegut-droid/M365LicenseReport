# Microsoft 365 License Report

A PowerShell-based Microsoft 365 licensing report that uses the Microsoft Graph PowerShell SDK to analyze user license assignments, usage, cost, and potential optimization opportunities.

## Provenance

This repository contains an adapted version of `ReportUserAssignedLicenses-MgGraph.PS1` from the Office365ITPros project. The source script and Practical 365 articles are referenced directly in the script header.

The intent of this repository is to preserve and develop the version I use as a technical working artifact while keeping the upstream provenance explicit.

## What the report does

The script builds a tenant licensing report that includes, where available:

- Direct and group-based Microsoft 365 license assignments
- Disabled service plans
- User sign-in activity and days since last sign-in
- Disabled and inactive accounts
- Duplicate license detection
- SKU utilization and purchased-versus-used counts
- License pricing and estimated annual/monthly cost analysis
- Cost analysis by country, department, company, and optionally cost center
- HTML output with conditional formatting
- Excel output when the `ImportExcel` module is installed, otherwise CSV output

## Authentication

The current version connects to Microsoft Graph using application/certificate authentication and reads these values from environment variables:

```text
ClientId
TenantId
graphthumb
```

Do not commit tenant IDs, application secrets, private keys, certificates, or other credentials to the repository.

## Local data files

The script expects tenant-specific SKU and service-plan lookup CSVs at:

```text
C:\temp\SkuDataComplete.csv
C:\temp\ServicePlanDataComplete.csv
```

These files are tenant-derived working data and are intentionally not included in this public repository.

## Output

Reports are written beneath:

```text
C:\Temp\License_Report\
```

The script always generates an HTML report. If the `ImportExcel` PowerShell module is available, it also produces an `.xlsx` report; otherwise it falls back to CSV.

## Dependencies

- PowerShell
- Microsoft Graph PowerShell SDK
- Appropriate Microsoft Graph application permissions for the data queried by the script
- Certificate-based application authentication configured for the target tenant
- Tenant-specific SKU and service-plan CSV files
- Optional: [`ImportExcel`](https://github.com/dfinke/ImportExcel) for Excel output

## Operational notes

This is an administrative reporting script, not a turnkey product. Review Graph permissions, file paths, pricing data, and tenant-specific assumptions before use in another environment.

License-cost figures are only as accurate as the pricing information supplied in the SKU data. Sign-in and usage interpretation should also be reviewed in context before taking license-removal action.

## Artifact identity

Within my broader knowledge and code system this repository is tracked as:

```text
code.m365.license-report
```

GitHub is the canonical home for the executable code. Supporting learning notes, operational context, and documentation can reference this repository without duplicating the script.

## License

See [LICENSE](LICENSE). Upstream attribution remains preserved in the script source.
