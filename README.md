# anime-games-launcher-cachix

A Cachix binary cache for [`an-anime-team/anime-games-launcher`](https://github.com/an-anime-team/anime-games-launcher).

> This repository and its CI setup were created with AI assistance.

## What this repo does

- Provides a GitHub Actions workflow (`.github/workflows/build-and-cache.yml`) that:
  - builds packages from the upstream flake: `github:an-anime-team/anime-games-launcher`
  - builds both packages: `anime-games-launcher` and `anirun`
  - pushes the built store paths to Cachix
- Runs on `push`, on a weekly schedule, and manually via `workflow_dispatch`

## How to use the binary cache (for users)

### Option 1: One-time (CLI)

```bash
# install cachix (if not installed yet)
nix profile install nixpkgs#cachix

# enable the cache
cachix use kazuha046
```

After that, `nix build` / `nix run` / `nixos-rebuild` will download prebuilt binaries from the cache when available.

### Option 2: NixOS configuration (`configuration.nix`)

```nix
{
  nix.settings = {
    substituters = [
      "https://kazuha046.cachix.org"
    ];
    trusted-public-keys = [
      "kazuha046.cachix.org-1:3SMPktyoEKDsELSFbxZEi7zgWUP8LFKhCYQBIZJsJ1k="
    ];
  };
}
```

### Option 3: `nix.conf` (user or system)

`~/.config/nix/nix.conf` or `/etc/nix/nix.conf`:

```conf
extra-substituters = https://kazuha046.cachix.org
extra-trusted-public-keys = kazuha046.cachix.org-1:3SMPktyoEKDsELSFbxZEi7zgWUP8LFKhCYQBIZJsJ1k=
```

## How to run/install the launcher with Nix

Run without installing:

```bash
nix run github:an-anime-team/anime-games-launcher
```

Build:

```bash
nix build github:an-anime-team/anime-games-launcher#anime-games-launcher
```

If the cache is configured correctly, Nix will fetch a prebuilt binary instead of compiling locally.

## Notes

- A binary cache only helps when the system/architecture and build hash match. This workflow currently builds on `ubuntu-latest` (`x86_64-linux`).
- Upstream project: https://github.com/an-anime-team/anime-games-launcher
- The launcher source code and license belong to the upstream project. This repository only contains CI/docs for caching.
