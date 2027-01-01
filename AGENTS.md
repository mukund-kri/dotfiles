# AGENTS.md

This repository manages personal dotfiles using **GNU Stow**. All configurations should be managed within this repository and symlinked to the appropriate locations in the home directory.

## Core Mandates
1. Layout in this project refers to zellij layouts
2. Look in the zellij/ folder for zellij layouts (`zellij/.config/zellij/layouts/`)
3. This is a personal repository; pushing directly to `main` is OK.

### Packages

Each top-level directory is a stow package:

| Package | Contents | Stowed to |
| --- | --- | --- |
| `zsh/` | `shellrc`, `bash_aliases`, `zshrc_linux`, `zshrc_macos` | `~/.zsh/` |
| `zellij/` | `config.kdl` and `layouts/*.kdl` | `~/.config/zellij/` |
| `git/` | `.gitconfig` | `~/.gitconfig` |
| `config/` | VS Code `settings.json` | `~/.config/Code/User/` |

On the Linux machine only `zsh` and `zellij` are currently stowed. `~/.gitconfig` is a separate, real file there, so changes in `git/` have no effect until that package is stowed. The editor in use is VSCodium (`codium`), which reads `~/.config/VSCodium/User/`, not the `config/` package's path.

### Tooling & Management

- **GNU Stow**: ALWAYS use `stow` to manage symlinks. Never manually symlink or copy files to the home directory if they belong in this repository.
- **Root Directory**: Perform all `stow` operations from the root of this repository (`~/.dotfiles`).
- **Target Directory Structure**: Within each top-level directory (e.g., `zsh/`, `git/`), the folder structure must mirror the target location in the home directory.
  - Example: `zsh/.zsh/` will be stowed as `~/.zsh/`.
  - Example: `config/.config/Code/User/settings.json` will be stowed as `~/.config/Code/User/settings.json`.

### OS-Specific Configurations

- **Entry point**: `~/.zshrc` is not managed by this repository. On Linux it sources `~/.zsh/zshrc_linux`.
- **Linux**: `zsh/.zsh/zshrc_linux` sources `shellrc` (common settings) and then `bash_aliases` (common aliases, including the zellij layout aliases).
- **macOS**: `zsh/.zsh/zshrc_macos` holds only macOS-specific settings. It does not source `shellrc` or `bash_aliases` itself.
- **Detection**: When making changes to shell environments, identify if the change is global (put in `shellrc`) or platform-specific (put in `zshrc_linux` or `zshrc_macos`).
- **Optional tools**: Guard tool setup with an existence check (e.g., `if [ -d ... ]`), as `shellrc` does, so shells still start on machines without the tool.

### Security & Privacy

- **No Secrets**: NEVER commit API keys, private tokens, passwords, or any sensitive credentials to this repository. Use external secret management or local-only files that are ignored by git (`.localrc`, `.env`, `*.pem`). Nothing sources `.localrc` by default.

## Workflows

### Adding New Dotfiles

1. Create a new directory for the application (e.g., `mkdir my-app`).
2. Replicate the target structure within that directory (e.g., `mkdir -p my-app/.config/my-app`).
3. Move/Create the configuration file there.
4. Run `stow my-app` from the repository root.

### Modifying Existing Dotfiles

1. Identify the package directory in the repository.
2. Edit the file directly within the repository.
3. If a new file is added to an existing package, `stow -R <package>` can be used to refresh the symlinks.

### Verifying Changes

- After making changes to shell configurations, check the syntax with `zsh -n <file>`, then use `source ~/.zshrc` to verify the changes. Removed aliases and variables only disappear in a new shell.
- Ensure that symlinks are correctly created and pointing to the intended files in this repository.

## Common Recipes

### Adding a Zellij Layout

1. Navigate to the layouts directory: `zellij/.config/zellij/layouts/`.
2. Create a new `.kdl` file with the desired layout configuration.
   - Example layout structure:
     ```kdl
     layout {
         pane split_direction="vertical" {
             pane cwd="/path/to/project" name="project-name" command="zsh" {
                 args "-c" "codium . && exec zsh"
             }
             pane cwd="/path/to/project" name="aux"
         }
     }
     ```
3. Launch codium in one of the panes on startup, unless the layout only runs services (e.g., `fullstack.kdl`) or needs another IDE (e.g., `timerapp-flutter.kdl`).
4. Add an alias to `zsh/.zsh/bash_aliases` for easy access:
   ```shell
   alias my-layout='zellij --layout my-layout'
   ```
5. No re-stow is needed when `~/.config/zellij` is a symlink to this repository.
6. Ask if I want to make git commit with the changes.

### Removing a Zellij Layout

1. Delete the `.kdl` file from `zellij/.config/zellij/layouts/`.
2. Remove its alias from `zsh/.zsh/bash_aliases`.
3. Ask if I want to make git commit with the changes.
