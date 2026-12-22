# Decisions

## Accepted

| # | Decision | Reason |
|---|---|---|
| 1 | nix-windows is a standalone flake that configurations import | Same relationship as nix-darwin, and reusable by others |
| 2 | Use the Nix module system with `windowsConfigurations.<host>` | Familiar options, merging and assertions |
| 3 | v1 evaluates in WSL on the same machine | Works today with standard Nix and needs no network service |
| 4 | Keep evaluation replaceable by a native Windows evaluator | WSL is a starting point, not a permanent requirement |
| 5 | Undo only what nix-windows manages | Matches the configuration without deleting manual changes |
| 6 | v1 covers winget, Scoop, settings, system features and user files | These are the parts needed to set up a real machine |
| 7 | v1 targets one personal Windows 11 machine with administrator rights | Company policy restrictions would complicate the first design |
| 8 | Implementation waits for a Windows machine | Key assumptions can only be tested there |

## Proposed

### Use DSC v3 as the main backend

DSC provides get, test and set operations with JSON input for most of the v1
scope. Direct PowerShell would mean writing those operations for every
setting. The cost is a dependency on resources that are mostly still 0.x.

DSC does not provide ownership, removal, elevation or recovery. Those belong
to the applier.

### Call `dsc.exe`, not `winget configure`

Both can apply DSC documents. Calling DSC directly gives control over its
version, phases and per-resource results.

### Write a DSC resource for Scoop

Scoop has an import command, but it only adds. A small resource with get, test
and set fits the same diff and ownership path as everything else.

## Open

| Question | Options | Leaning | Decide in |
|---|---|---|---|
| Applier language | PowerShell 7, Windows PowerShell 5.1, Rust | PowerShell 7 for M2, then review. 5.1 ships with Windows but handles JSON less well. Rust gives one executable but adds a build and signing step | M1 |
| DSC installation | Bundled ZIP, Store package | Pinned ZIP, as it has the feature resources | M1 |
| Applying resources | One call each, batches | One call each, unless too slow | M1 |
| Unpinned packages | Install once, upgrade on switch | Install once, with a separate upgrade command | M4 |
| Binary files in `home.file` | Encode in the plan, copy beside it | Not in v1 | After v1 |
| Licence | MIT, other | Not chosen | Before accepting contributions |
