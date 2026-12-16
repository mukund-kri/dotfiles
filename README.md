# My .dotfiles

Collection of my dot files. I use the amazing ***GNU Stow*** to manage symlinks
of my dot files.

### Packages

| Package | What it has | Symlinked to |
| --- | --- | --- |
| `zsh` | Shell settings and aliases for Linux and macOS | `~/.zsh/` |
| `zellij` | Zellij config and project layouts | `~/.config/zellij/` |
| `git` | Git config | `~/.gitconfig` |
| `config` | VS Code settings | `~/.config/Code/User/` |

### Usage

Clone this repository to `~/.dotfiles` and run `stow` from inside it:

```shell
cd ~/.dotfiles
stow <dot_files_folder>
```

This command will make a symlink from all the files in the `dot_files_folder` to
similarly named files in the user's directory.

`~/.zshrc` is not part of this repository. On Linux, add this line to it after
stowing `zsh`:

```shell
source ~/.zsh/zshrc_linux
```

### Zellij layouts

Each layout in `zellij/.config/zellij/layouts/` has an alias in
`zsh/.zsh/bash_aliases`. For example, `dotfiles` opens this repository.

See [AGENTS.md](AGENTS.md) for conventions and for how to add or remove a layout.
