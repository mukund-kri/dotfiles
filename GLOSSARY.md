# Dotfiles

Personal environment configuration managed as symlinkable collections of tool settings, shell behavior, and workspace definitions across machines.

## Language

**Package**:
A top-level collection of configuration files for a single tool or area, structured to mirror the user's home directory.
_Avoid_: Folder, dot_files_folder, module

**Stowed Package**:
A **Package** whose configuration is actively symlinked into the current machine's home directory.
_Avoid_: Active folder, installed package

**Unstowed Package**:
A **Package** tracked in this repository that is not currently symlinked on a given machine, either because it is dormant or replaced by a **Local-only File**.
_Avoid_: Unused package, dead package

**Layout**:
A named Zellij workspace definition describing its pane arrangement, working directories, and startup commands.
_Avoid_: Workspace, session, template

**Layout Alias**:
The shell shortcut that launches a corresponding **Layout** by name.
_Avoid_: Launcher, shortcut

**Local-only File**:
A configuration file kept directly on a machine outside every **Package**, either because it holds secrets or serves as a machine-specific entry point.
_Avoid_: Untracked file, override

**Primary Editor**:
The default graphical code editor expected to open automatically for coding **Layouts** unless a **Layout** runs only services or explicitly requires a different tool.
_Avoid_: Default IDE, VS Code (when referring to the role rather than the specific product)
