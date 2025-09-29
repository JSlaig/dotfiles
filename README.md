# dotfiles

This is my personal dotfiles setup, managed with [GNU Stow](https://www.gnu.org/software/stow/). It includes a separate **Neovim** configuration, tracked as a Git submodule under `.config/nvim`.

On Arch Linux, you can install stow. with:

    sudo pacman -S stow

Clone this repo into your home folder with submodules enabled:

    cd ~
    git clone --recurse-submodules https://github.com/JSlaig/dotfiles
    cd dotfiles

If you already cloned without `--recurse-submodules`, run:

    git submodule update --init --recursive

When pulling changes, always include the submodules:

    git pull --recurse-submodules

From inside `~/dotfiles`, you can stow everything into your home directory:

    stow. -t ~ .config

Or only stow Neovim:

    stow. -t ~ .config/nvim

Some configs require manual updates after installation:

- `~/.config/hyper/bindings.conf` → adjust your keybindings  
- `~/.config/hyper/hyprland.conf` → update specific bindings and options (e.g. cursor styles)  
- `~/.config/hyper/monitors.conf` → set up your monitor configuration (resolution, refresh rate, scaling)  

Make sure to check these files so the setup matches your hardware and workflow.

In short: clone `dotfiles` into `~` with `--recurse-submodules`, install `stow.` with pacman, run `stow.` inside `~/dotfiles` to symlink configs, and update `bindings.conf`, `hyperlamp.conf`, and `monitors.conf` as needed.
