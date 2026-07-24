## Getting Started From Existing Dotfiles

`adopt` is the quickest way in: point it at files you already have and it moves them into
your dotfiles repo, symlinks them back, and writes the config entries for you.

```bash
mkdir ~/dotfiles && cd ~/dotfiles
hidedot init
hidedot adopt ~/.zshrc ~/.gitconfig ~/.config/nvim
hidedot status
```

That leaves a repo laid out like the paths it adopted, with the leading dots dropped:

```
~/dotfiles
├── hidedot.conf.yaml
├── zshrc              <- was ~/.zshrc
├── gitconfig          <- was ~/.gitconfig
└── config
    └── nvim           <- was ~/.config/nvim
```

Use `--to` when you want a different layout, and `--no-config` when you'd rather paste the
entry yourself:

```bash
hidedot adopt ~/.zshrc --to zsh/zshrc
hidedot adopt ~/.zshrc --no-config
hidedot adopt ~/.zshrc --dry-run   # preview the move and the resulting config
```

## Basic Usage

```bash
# Create symlinks (default command)
hidedot

# Or explicitly
hidedot link

# Check status of all symlinks
hidedot status

# Remove symlinks
hidedot unlink

# Remove symlinks and restore backups
hidedot unlink --restore
```

## Basic Configuration

```yaml
- defaults:
    link:
      relink: true
      force: true
      backup: true  # Enable automatic backups
  
  create:
    - ~/.config
    - ~/.local/bin
  
  link:
    ~/.config/nvim: ~/.mydotfiles/nvim
    ~/.zshrc: ~/.mydotfiles/zsh/zshrc
```

## Advanced Configuration

```yaml
- defaults:
    link:
      relink: true
      force: true
      backup: true
  
  profile: personal  # Use with --profile personal
  
  create:
    - ~/.config/nvim
    - ~/.local/share/fonts
  
  link:
    ~/.config/nvim: nvim
    ~/.zshrc: zsh/zshrc
    ~/.tmux.conf: tmux/tmux.conf
  
  git:
    ~/.oh-my-zsh:
      url: https://github.com/ohmyzsh/ohmyzsh.git
      description: "Oh My Zsh"
    ~/.tmux/plugins/tpm:
      url: https://github.com/tmux-plugins/tpm.git
      description: "Tmux Plugin Manager"
  
  shell:
    - [fc-cache -fv, "Rebuild font cache"]
    - [touch ~/.hushlogin, "Create hushlogin"]
  
  hooks:
    pre_link:
      - echo "Setting up dotfiles..."
    post_link:
      - echo "Dotfiles configured!"
```

## Using Templates

```yaml
- link:
    # Dynamic config based on hostname
    ~/.config/git/config: ./git/config-{{ .Hostname }}
    
  shell:
    - ["echo 'Setting up {{ .Username }} on {{ .OS }}'", "Show setup info"]
```

## Multi-Profile Setup

```yaml
# Personal machine
- profile: personal
  link:
    ~/.gitconfig: ./git/gitconfig-personal

# Work machine  
- profile: work
  link:
    ~/.gitconfig: ./git/gitconfig-work

# Common config (always applied)
- create:
    - ~/.config
```

Run with:
```bash
hidedot --profile personal
hidedot --profile work
```

## Shell Commands with Stdin

```yaml
- shell:
    # Simple array format
    - [echo "Hello", "Say hello"]
    
    # Map format with stdin (for creating files)
    - command: "cat > ~/.config/myapp/settings.json"
      description: "Create app settings"
      stdin: |
        {
          "theme": "dark",
          "autosave": true
        }
```

## Backup Management

```bash
# Create manual backups
hidedot backup create

# List all backups
hidedot backup list

# Remove symlinks and restore from backup
hidedot unlink --restore
```

## Debugging and Testing

```bash
# Preview all changes without making them
hidedot --dry-run

# Verbose output for debugging
hidedot --verbose

# Combine dry-run and verbose
hidedot -n -v

# Check current symlink status
hidedot status
```

## Command Line Examples

```bash
# Use custom config file
hidedot -c ~/dotfiles/config.yaml

# Apply only work profile
hidedot --profile work

# Quiet mode (errors only)
hidedot --quiet

# Disable colors (for scripts/CI)
hidedot --no-color

# Disable automatic backups
hidedot --no-backup
```
