# README

[Read the comp guide](https://miguelrodo.github.io/comp/).

This repository provides infastructure for the project to _[Briefly describe the aims and context of the analysis or research project here.]_

See [Workspace setup](#workspace-setup) for details on how to set up a [multi-repository R-based development environment](#multi-repository-workflow) and a [containerised development environment](#r-development-container) for this project.

## Contact

For more information, please contact:  
- [Name], [Email Address]  
- [Name], [Email Address]

## Links

- [URLs to data sources (e.g. OneDrive), GitHub repositories, publications, etc.]

## Details

[Methods, timeline, team, data sources, software/tools, etc.]

## Workspace setup

This repository provides infrastructure for a multi-repository R-based research project.
It can be used both to **set up a containerised development environment** and to **manage a VS Code workspace spanning multiple repositories** — both of which are optional.

<!--

You may use this repository:

- as part of an existing project, to quickly reproduce or continue analysis, or  
- as a starting point for new projects with similar infrastructure needs.

!-->

### Multi-repository workflow

This repo supports easy setup of a multi-repository workspace on Linux, macOS or Windows.

1. **Specify repositories**  
   Edit `repos.list` in the root. See its header for format details.

2. **Clone repositories**  
   ```bash
   scripts/clone-repos.sh
   ```

  * Works on any OS with Git.
  * On Windows, run in Git Bash (from Git for Windows).

3. **Create a VS Code workspace (optional)**

   ```bash
   scripts/vscode-workspace-add.sh
   ```

   * Requires any version of `Python` or the `jq` utility.
   * Then in VS Code: **File → Open Workspace from File…** → select `entire-project.code-workspace`.

### R development container

Open the project in a Dev Container or Codespace. [The configuration](.devcontainer/devcontainer.json)
selects the [production image](https://github.com/MiguelRodo/devcontainers/tree/main)
`ghcr.io/miguelrodo/devcontainers-main@sha256:615ab3d212b00977847d3703068eb3187f97416113fc6a3a4f35df0420e939ff` with R 4.6.2, Bioconductor 3.24
and [renv-cache 1.19.1](https://miguelrodo.github.io/DevContainerFeatures/features/renv-cache.html).
The feature is already installed in the image. Opening or reconnecting leaves
project package installation and updates under your control.

#### Restore a project

From the project root, select the intended renv profile, then check its lockfile
before restoring. A missing lockfile can otherwise produce a successful exit
without restoring anything.

```sh
Rscript -e 'p <- renv::paths$lockfile(project = getwd()); print(p); stopifnot(file.exists(p))' &&
  renv-cache-restore --restore
```

For a new project, run `renv-cache-init` only when you want to create activation
files and a lockfile.

#### Rebuilds and offline use

The baked cache includes a small verification fixture. For offline use, build
a project image with the intended lockfile and its exact renv version. When
using the renv-cache feature's `repositories` option, start from a base without
the feature and check that the build fetched the intended lockfile.

The writable library, cache, state and sandbox under `/renv/runtime` last for the
life of the container. To keep them across rebuilds, mount private storage there
that the development user can write to. Keep the baked `/renv/cache` visible and
use separate storage for incompatible images.

Before relying on offline use, disable networking and restore the actual project
lockfile into a fresh library. Check the exact renv version and load a required
package in R. Start R again and repeat the checks to verify the cached links.

#### R console

Run `arf` in a container terminal. For users of the VS Code R extension,
the template selects arf and enables bracketed paste. On creation, the image runs
`setupmjr r` to configure arf and create `~/.lintr` if absent. Run `arf config check`
to verify the settings. [R setup](https://miguelrodo.github.io/setupmjr/r.html)
covers lint rules and how to override them.

#### Optional dotfiles

Review the [SATVILab dotfiles](https://github.com/SATVILab/dotfiles) before
applying additional personal settings inside the container.

```bash
git clone https://github.com/SATVILab/dotfiles.git "$HOME"/dotfiles
"$HOME"/dotfiles/install-env.sh dev
```

See `https://github.dev/SATVILab/dotfiles` for more information on the dotfiles repository.
