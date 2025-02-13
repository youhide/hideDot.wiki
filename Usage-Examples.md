## Basic Configuration

```yaml
- defaults:
    link:
      relink: true
      force: true
  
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
```