# nix-windows

Declarative Windows 11 configuration using the Nix module system, in the
spirit of [nix-darwin](https://github.com/nix-darwin/nix-darwin).

> **Status: design only.** There is no working code yet. Implementation starts
> when a Windows 11 test machine is available. See the [roadmap](ROADMAP.md).

## Idea

Describe a Windows machine as a flake output, next to your
`nixosConfigurations` and `darwinConfigurations`. Nix evaluates it to a plain
JSON plan. A small program on Windows applies that plan, mostly through
[Microsoft DSC v3](https://github.com/PowerShell/DSC).

```nix
# Proposed interface. Names may change.
{
  inputs.nix-windows.url = "github:Napolitain/nix-windows";

  outputs = { nix-windows, ... }: {
    windowsConfigurations.my-pc = nix-windows.lib.windowsSystem {
      modules = [
        {
          windows.primaryUser = "alice";

          winget.packages = {
            "Git.Git" = { };
            "Microsoft.PowerToys".version = "0.90.0";
          };

          scoop.packages = [ "main/ripgrep" ];

          system.defaults.personalization.appsUseLightTheme = false;
          environment.userVariables.EDITOR = "hx";

          home.file.".gitconfig".source = ./gitconfig;
        }
      ];
    };
  };
}
```

```console
$ windows-rebuild diff   --flake .#my-pc   # show what would change
$ windows-rebuild switch --flake .#my-pc   # apply it
```

## Planned for v1

- Winget and Scoop packages
- Windows settings, as typed options over the registry
- Services, firewall rules, optional features and environment variables
- Files in the user profile
- Undoing what nix-windows applied once it leaves the configuration, while
  leaving manual changes alone

## What it will not do

- Build Windows software with Nix, or provide `/nix/store` on Windows.
- Switch atomically. Installers and registry writes change the machine in
  place, so a failed switch can be partly applied.
- Restore a machine exactly. Rollback re-applies an older configuration.
- Manage secrets in v1. Plans are readable in the Nix store.

## Documents

| Document | Contents |
|---|---|
| [Architecture](ARCHITECTURE.md) | Components, plan format, activation and ownership |
| [Roadmap](ROADMAP.md) | Milestones, exit criteria and risks |
| [Decisions](docs/decisions.md) | Choices made, reasons and open questions |
| [Research](docs/research.md) | Checked facts about DSC, WinGet, Scoop and prior art |
