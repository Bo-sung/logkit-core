# LogKit.Core

Shared .NET 8 storage, CSV parsing, API key authentication, metrics, and export DTO library for [LogKit](https://github.com/Bo-sung/logkit) ingest servers and game-specific analytics servers ([logkit-analytics-template](https://github.com/Bo-sung/logkit-analytics-template)).

## Contents
- **Authentication**: `ApiKeys.cs` (constant-time SHA-256 role/project key validation, collision rejection, fail-closed empty admin key), `ApiKeyAuth.cs` (ASP.NET Core middleware with GET-download-only `?key=` restriction)
- **Storage & Atomic I/O**: `CsvSessionStore.cs` (immutable session ownership, exact session glob matching, streaming CSV merge, CSV formula neutralization), `StorageFile.cs` (Windows NTFS `FileRenameInfoEx` atomic replace + `FileShare.Delete`), `StorageOptions.cs`
- **CSV & Summary**: `CsvText.cs` (RFC 4180 streaming parser), `SessionSummary.cs`, `SessionQuery.cs`, `Metrics.cs`, `AppVersionOrder.cs`
- **Contracts**: `Dto.cs`, `ExportModels.cs`, `UploadSummary.cs`

## Usage as Git Submodule
```bash
git submodule add https://github.com/Bo-sung/logkit-core.git server/core
```
