# GitPuller

GitPuller updates multiple Git repositories with one command. Point it at a directory containing your repositories, and it will find them, choose the appropriate branch, and pull available changes.

## Requirements

- Node.js 18 or newer
- Git available from your terminal

## Install

```bash
npm install -g @themranderson/gitpuller
```

Confirm the command is available:

```bash
gitpuller --help
```

## Quick start

Create a configuration file such as `~/.config/gitpuller/config.json`:

```json
{
  "rootPath": "/home/your-name/Repo"
}
```

Then run:

```bash
gitpuller --config ~/.config/gitpuller/config.json
```

`rootPath` is the directory containing the repositories you want GitPuller to update. GitPuller discovers repositories up to two directories below that location.

If you run `gitpuller` without `--config`, it looks for `config.json` in your current directory.

## Configuration

The only required setting is `rootPath`.

```json
{
  "rootPath": "/home/your-name/Repo",
  "switchToBranch": false,
  "repos": {
    "legacy-project": "develop"
  },
  "excludeRepos": [
    "archived-project"
  ],
  "additionalRepos": [
    {
      "path": "/home/your-name/work/special-project",
      "branch": "main"
    }
  ]
}
```

- `rootPath` — Directory GitPuller scans for repositories.
- `switchToBranch` — Whether GitPuller may temporarily switch branches. Defaults to `false`.
- `repos` — Branch overrides keyed by repository folder name. Use this for repositories whose update branch is not `main` or `master`.
- `excludeRepos` — Repository folder names to skip. Matching is case-insensitive.
- `additionalRepos` — Repositories outside `rootPath`, each with a `path` and optional `branch`.

An editable starting point is included as `config.example.json`.

## How branches are selected

For each repository, GitPuller uses:

1. The branch specified for that repository in `repos`.
2. Otherwise, `main` if it exists locally.
3. Otherwise, `master` if it exists locally.

If neither branch exists and no override is configured, the repository is skipped.

## Branch switching and local changes

By default, `switchToBranch` is `false`. Repositories currently on a different branch are skipped, so GitPuller does not change your checked-out branch.

When `switchToBranch` is `true`, GitPuller:

1. Stashes uncommitted changes when necessary.
2. Switches to the selected update branch.
3. Pulls changes from `origin`.
4. Switches back to the original branch.
5. Restores the stash.

Errors in one repository are reported without stopping the remaining repositories.

## Commands

Use a specific configuration file:

```bash
gitpuller --config /path/to/config.json
```

Use `config.json` from the current directory:

```bash
gitpuller
```

Show help:

```bash
gitpuller --help
```

## Supported platforms

GitPuller works on Linux, macOS, and Windows.
