# Roadmap

Work is paused until a Windows 11 test machine is available. Milestones are
ordered by dependency and have no dates. Each one ends with something usable
or a decision.

| | Milestone | Result |
|---|---|---|
| M0 | Design | These documents |
| M1 | Windows experiments | Assumptions confirmed or corrected |
| M2 | First full path | One registry value applied from a flake |
| M3 | Ownership | Safe removal and recovery |
| M4 | Packages | Winget and Scoop |
| M5 | System and files | Remaining v1 options |
| M6 | v1 | Daily use on a real machine |

## M1: Windows experiments

Done by hand, before writing the applier. Record results in
[research.md](docs/research.md).

- [ ] Install the DSC ZIP package and list its resources. The feature
      resources are not in the Store package.
- [ ] Call `dsc.exe` from WSL. Check paths, encoding, exit codes and arguments.
- [ ] Start one elevated process from WSL and collect its result.
- [ ] Set, test and delete one registry value with DSC.
- [ ] Install, pin and remove a package with WinGet's DSC resource. Check its
      behaviour with and without elevation.
- [ ] Set one firewall rule and one optional feature without affecting others.
- [ ] Measure the cost of one DSC call per resource.

**Done when** every "to test" item in the research notes has an answer and the
open decisions that depend on them are settled.

## M2: First full path

- [ ] Flake, `lib.windowsSystem` and the plan schema
- [ ] `dsc.resources` and one typed `system.defaults` option
- [ ] Evaluation tests that run on Linux and macOS, without Windows
- [ ] `windows-rebuild build`, `diff` and `switch` from WSL

**Done when** a second `switch` in a row reports no changes.

## M3: Ownership

- [ ] Ledger, generations and an interrupted-run check
- [ ] Removal, restoration and changed-by-hand detection
- [ ] The elevated system phase
- [ ] `windows-rebuild rollback`

**Done when** every row of the
[removal table](ARCHITECTURE.md#ownership-and-removal) that applies to
settings has a test, including one with the applier killed midway.

This comes before packages because wrongly removing software is the most
damaging mistake this project can make.

## M4: Packages

- [ ] Winget packages, including Microsoft Store apps and version pins
- [ ] Scoop buckets and packages
- [ ] Tests that pre-installed packages are kept on removal

## M5: System and files

- [ ] Services, firewall rules and optional features
- [ ] User and machine environment variables
- [ ] Text files in the user profile
- [ ] A useful set of typed Windows settings
- [ ] Reboot reporting

## M6: v1

- [ ] Bootstrap guide for a fresh Windows 11 install
- [ ] Generated option reference
- [ ] Windows CI for the applier, if hosted runners allow it
- [ ] A real machine managed through repeated updates and one rollback

## After v1

- Native evaluation on Windows, without WSL
- Deployment over SSH
- User-only mode for machines without administrator rights
- Secrets
- Exporting an existing machine as a starting configuration

## Main risks

| Risk | Response |
|---|---|
| Removal deletes something the user wanted | Ledger first, keep pre-existing items, leave anything changed by hand |
| DSC resources change; many are still version 0.x | Pin a DSC version and test upgrades |
| A Windows update moves or ignores a registry setting | Record tested Windows builds and keep `dsc.resources` available |
| Installers behave differently under elevation | Test early in M1 |
| One DSC process per resource is slow | Measure in M1, then batch if needed |
