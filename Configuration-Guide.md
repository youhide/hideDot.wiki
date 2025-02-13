hideDot uses a YAML configuration file (default: `hidedot.conf.yaml`) to manage your dotfiles setup. The configuration file supports multiple sections that can be executed in sequence.

## Configuration Sections

### Defaults Section

```yaml
defaults:
  link:
    relink: true   # Replace incorrect symlinks
    force: true    # Remove existing files/directories
```

### Create Section

Use the `create` section to ensure directories exist:

```yaml
create:
  - ~/.config
  - ~/.local/bin
```

### Link Section

The `link` section manages symlinks between your dotfiles and their target locations:

```yaml
link:
  ~/.config/nvim: ~/.mydotfiles/nvim
  ~/.zshrc: ~/.mydotfiles/zsh/zshrc
```

### Git Section

Clone git repositories with optional descriptions:

```yaml
git:
  ~/.oh-my-zsh:
    url: https://github.com/ohmyzsh/ohmyzsh.git
    description: "Oh My Zsh"
```

### Shell Section

Execute shell commands with descriptions:

```yaml
shell:
  - [touch ~/.hushlogin, "Create hushlogin"]
```

# Features

## Path Handling

- **Home Directory Expansion**: Automatically expands `~` to the user's home directory
- **Relative Path Support**: Source paths are relative to the executable directory
- **Absolute Path Support**: Both source and target paths can be absolute

## Symlink Management

- **Duplicate Detection**: Automatically detects and removes duplicate symlinks
- **Parent Directory Creation**: Creates parent directories for symlinks if they don't exist
- **Relinking Support**: Optional automatic replacement of incorrect symlinks
- **Force Mode**: Optional removal of existing files/directories

## Safety Features

- **Dry Run Mode**: Preview changes without making them using `--dry-run`
- **Path Verification**: Checks for existence and type (file/directory) before operations
- **Error Handling**: Comprehensive error checking and reporting
