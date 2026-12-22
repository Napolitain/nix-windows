# Architecture

This is a proposal. Nothing here is implemented, and Windows behaviour marked
"to test" in the [research notes](docs/research.md) could change it.

## Overview

```mermaid
flowchart TD
  config["windowsConfigurations.&lt;host&gt;"] --> eval["Nix module evaluation"]
  eval --> plan["plan.json"]
  plan --> applier["Applier on Windows"]
  ledger[("Ledger")] <--> applier
  applier --> user["User phase, not elevated"]
  applier --> system["System phase, elevated"]
  user --> dsc["dsc.exe"]
  system --> dsc
  dsc --> resources["Registry, winget, services, firewall, files, Scoop"]
```

| Component | Runs on | Responsibility |
|---|---|---|
| Modules | Any Nix evaluator | Typed options, defaults, assertions |
| Plan | Data only | The full desired state of one host |
| `windows-rebuild` | WSL in v1 | Evaluate, deliver the plan, start the applier |
| Applier | Windows | Diff, ordering, ownership, elevation, calling DSC |
| DSC resources | Windows | Read and change one kind of state |

## The plan is the boundary

`plan.json` is the only thing passed from Nix to Windows. Two rules keep both
sides replaceable:

1. **Producing it needs evaluation only.** No derivation is built and there is
   no import-from-derivation. `nix eval --json` on
   `config.system.build.plan` is enough.
2. **Applying it needs no Nix.** The plan has no `/nix/store` references, and
   evaluation fails if one appears in it.

v1 evaluates with Nix in WSL. A native Windows evaluator could later replace
it without changing the modules, plan or applier. One candidate is
[nix-lean](https://github.com/Napolitain/nix-lean), which is experimental and
does not yet support flake inputs or fetching. The modules therefore depend
only on `nixpkgs.lib`.

Illustrative shape:

```json
{
  "schemaVersion": 1,
  "host": "my-pc",
  "primaryUser": "alice",
  "resources": [
    {
      "id": "registry:HKCU\\Software\\Example:Enabled",
      "phase": "user",
      "type": "Microsoft.Windows/Registry",
      "properties": {
        "keyPath": "HKCU\\Software\\Example",
        "valueName": "Enabled",
        "valueData": { "DWord": 1 }
      },
      "dependsOn": [],
      "onRemove": "restore"
    }
  ]
}
```

`id` identifies the managed object, not its position in the configuration.
Two modules that produce the same `id` with different properties cause an
evaluation error. The applier rejects a `schemaVersion` it does not know.

## Modules

| Namespace | Backend | Phase |
|---|---|---|
| `winget.packages` | WinGet's DSC package resource | User, see below |
| `scoop.buckets`, `scoop.packages` | Our own DSC resource calling `scoop` | User |
| `system.defaults.*` | `Microsoft.Windows/Registry` | By registry hive |
| `services.*` | `Microsoft.Windows/Service` | System |
| `networking.firewall.rules` | `Microsoft.Windows/FirewallRuleList` | System |
| `windows.optionalFeatures` | `Microsoft.Windows/OptionalFeatureList` | System |
| `environment.*Variables` | `Microsoft.Windows/EnvironmentVariable` | By scope |
| `home.file` | `Microsoft.Filesystem.File/Content` | User |
| `dsc.resources` | Any DSC resource | Declared |

- `dsc.resources` is the escape hatch for state without a typed option.
- Typed options default to `null`, meaning "not managed".
- `home.file` covers UTF-8 text in v1, which is what the DSC resource supports.
- WinGet's resource has no scope setting, so v1 cannot promise a per-user or
  machine-wide install. Installers may show their own UAC prompt.

Home Manager is not reused. Its modules assume Unix paths, a Nix store and
activation scripts. Plain values and files can still be shared between hosts.

## Switching

`windows-rebuild switch` will:

1. Evaluate the plan and copy it to a new generation directory on Windows.
2. Compare it with the ledger and the machine, then show the changes.
3. Run the user phase as the logged-in user.
4. Run the system phase, if needed, after one UAC prompt.
5. In each phase, apply additions and changes first, then removals in reverse
   dependency order.
6. Mark the generation current only if both phases succeed.
7. Report whether a reboot is needed. It never reboots by itself.

**The phases are separate because** DSC checks that it is elevated but does not
elevate itself. Running everything elevated would also create user files and
Scoop installs under the wrong privileges.

**Failures.** DSC stops at the first resource that fails and undoes nothing.
The applier updates the ledger after each resource, so running `switch` again
continues from the real state. This means calling DSC in small steps rather
than once for the whole plan.

**Diff.** DSC's what-if mode is not enough. It cannot preview removals that
only the ledger knows about, and it returns an error for some script resources.
The applier combines the ledger comparison with DSC `test` results.

**Rollback** applies an earlier plan through the same path. Package versions
only return if they were pinned and are still available.

## Ownership and removal

DSC has no memory of earlier configurations, so nix-windows keeps a ledger.
Before first managing an object, it records whether the object existed and,
for small values, its previous content.

| State before nix-windows | When removed from the configuration |
|---|---|
| Package absent | Uninstall it |
| Package already installed | Keep it and stop managing it |
| Setting absent | Delete it |
| Setting had a value | Restore that value |
| Text file existed | Restore the backup |
| Anything changed since the last switch | Leave it, warn and stop managing it |

Intent is written to the ledger before each change and the result after it. An
interrupted run can then be recognised and checked. Objects nix-windows never
managed are not touched, and there is no "remove everything undeclared" mode
in v1.

Firewall rules and optional features use list resources. They are applied one
entry at a time, so that each entry has its own ownership record.

## State on Windows

| Location | Contents | Writable by |
|---|---|---|
| `%ProgramFiles%\nix-windows` | Applier and DSC resources | Administrators |
| `%ProgramData%\nix-windows` | System plans and ledger | Administrators |
| `%LOCALAPPDATA%\nix-windows` | User plans, ledger and backups | The user |

`%ProgramData%` lets ordinary users create files by default, so the directory
needs an explicit access list.

## Security

- **Elevation.** The elevated process runs only code from `%ProgramFiles%`. It
  copies the plan into its protected directory, then checks that copy against
  the hash shown at the prompt. This prevents another user process from
  swapping the plan after review.
- **Trust.** A configuration can install software and change the system as an
  administrator. Applying someone else's flake means trusting it fully.
- **Packages.** WinGet and Scoop download from outside the flake, so
  `flake.lock` does not pin them. Version pins do not make them reproducible.
- **Secrets.** Plans, ledgers and backups are plain text. Secret values must
  not go in options.
