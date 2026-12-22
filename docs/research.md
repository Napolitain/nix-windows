# Research notes

Checked on 2026-12-22 by reading source and documentation. **Nothing was run
on Windows.** Versions: DSC 3.3.0, WinGet 1.30.320, Scoop 0.6.0.

## DSC engine

| Finding | Effect on the design |
|---|---|
| `config set` returns on the first resource error ([source][engine]) | The applier tracks progress itself |
| A required security context is checked, not obtained ([source][engine]) | The applier handles elevation |
| What-if uses native support, or falls back to `test`. It returns an error for resources that do their own pre-test and lack what-if ([source][command]) | What-if alone cannot power `diff` |
| `_exist: false` calls `delete`, unless `set` handles it. With neither, it is an error ([source][engine]) | Removal must be checked for each resource type |
| `dependsOn` is supported and resources run in sequence ([source][engine]) | Ordering can map directly |
| DSC keeps no record of earlier documents that could drive removal | A ledger is required |

## DSC resources

From the 3.3.0 manifests:

| Resource | Version | Removal through `_exist` | Native what-if | `set` declares elevation |
|---|---|---|---|---|
| `Microsoft.Windows/Registry` | 1.0.0 | Yes, `delete` | Yes | No |
| `Microsoft.Windows/EnvironmentVariable` | 0.1.0 | Yes, in `set` | No | No |
| `Microsoft.Windows/FirewallRuleList` | 0.3.0 | Yes, in `set` | Yes | Yes |
| `Microsoft.Windows/Service` | 0.1.1 | Not declared | Yes | Yes |
| `Microsoft.Windows/OptionalFeatureList` | 0.1.1 | Not declared | No | Yes |
| `Microsoft.Filesystem.File/Content` | 0.1.0 | In schema, not in manifest | No | No |

- Registry declares no elevation because it depends on the hive. Writing to
  `HKLM` normally needs it.
- The file resource accepts `_exist: false` in its schema, but its manifest
  declares neither `delete` nor that `set` handles it. By the engine rule
  above, removal through a configuration document would fail. To test.
- `OptionalFeatureList` and `FeatureOnDemandList` are only in the ZIP package
  ([announcement][dsc32]).

## WinGet

- WinGet includes DSC resources for packages, sources, user settings and
  administrator settings.
- The [package resource][winget] accepts `id`, `source`, `version`,
  `matchOption`, `useLatest`, `installMode`, `acceptAgreements` and `_exist`.
- It has no install scope. The source lists that as future work.

## Scoop

- `scoop import` restores configuration, buckets and apps from JSON. It does
  not remove apps missing from the file ([source][scoop]).

## Prior art

| Project | Relation |
|---|---|
| [nix-darwin](https://github.com/nix-darwin/nix-darwin) | Main model for the interface |
| [nix-winget](https://github.com/nulladmin1/nix-winget) | Manages winget from NixOS-WSL. Last pushed January 2025 |
| [nazm](https://github.com/LGUG2Z/nazm) | Declarative Windows configuration. Last pushed December 2022 |

A brief search found no project covering the whole scope here. It was not
exhaustive.

## To test on Windows

- Behaviour of `dsc.exe` when started from WSL
- Elevation from WSL, including how results are returned
- WinGet's DSC resource with and without elevation, and with Store apps
- Whether a list resource with one entry leaves all other entries unchanged
- Service and optional feature removal or restoration
- File removal through DSC
- How literal strings that start with `[` must be escaped, since DSC uses
  that syntax for expressions
- Time taken by one DSC call

[engine]: https://github.com/PowerShell/DSC/blob/v3.3.0/lib/dsc-lib/src/configure/mod.rs
[command]: https://github.com/PowerShell/DSC/blob/v3.3.0/lib/dsc-lib/src/dscresources/command_resource.rs
[dsc32]: https://devblogs.microsoft.com/powershell/announcing-dsc-v3-2-0/
[winget]: https://github.com/microsoft/winget-cli/blob/v1.30.320/src/AppInstallerCLICore/Commands/DscPackageResource.cpp
[scoop]: https://github.com/ScoopInstaller/Scoop/blob/v0.6.0/libexec/scoop-import.ps1
