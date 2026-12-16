## Platform support

The automated installation has been tested on Ubuntu 24.04 or later with GNOME, and on Pop!_OS 24.04 with COSMIC.

## Setup

### 1. Install prerequisites

```bash
sudo apt update
sudo apt install curl git ca-certificates
```

### 2. Clone the repository

Clone over HTTPS, no SSH key is needed. Keep the checkout in place after setup, since the installed symlinks point into it.

```bash
git clone https://github.com/liam-od/config.git
cd config
```

### 3. Install mise and its tools

Optionally edit `dotfiles/.config/mise/config.toml` to choose your tools and versions. Keep `ansible-core`, plus `bitwarden` and `jq` if you plan to use the restore scripts. Run as your normal user:

```bash
./setup
```

This installs mise if missing, symlinks its global config without overwriting an existing.

### 4. Prepare local configuration

Before running Ansible, put these two Git-ignored files in the checkout:

- `host_vars/localhost.yml` — set `git_user_name` and `git_user_email`.
- `dotfiles/.ssh/config` — configure your SSH hosts and identity paths.

Either copy them from a backup, [restore them from Bitwarden](#restore-from-bitwarden-optional), or start from the examples and edit the copies:

```bash
install -m 600 host_vars/localhost.yml.example host_vars/localhost.yml
install -m 600 dotfiles/.ssh/config.example dotfiles/.ssh/config
```

Ansible symlinks `~/.ssh/config` to `dotfiles/.ssh/config` in this checkout. It can replace an existing `~/.ssh/config`, so back up or merge any settings you want to keep before running the Ansible phase. SSH keys are separate: place or restore them at the paths referenced by your SSH config.

#### Restore from Bitwarden (optional)

From the repository root, start a shell with the mise-installed tools on `PATH`, then restore `localhost.yml` and `config` from a uniquely named Secure Note:

```bash
"$HOME/.local/bin/mise" exec -- bash
```

In that shell, run `bw login` only if you are not already logged in:

```bash
bw login
export BW_SESSION="$(bw unlock --raw)"
./scripts/restore-config "Config"
```

The script requires one exact item match and one attachment of each filename, then writes both files to the paths above with mode `0600`.

To also restore a Bitwarden SSH Key item, make sure `ssh-keygen` is available (`sudo apt install openssh-client` if needed), then run:

```bash
./scripts/restore-keys "master"
```

The script writes the private key to `~/.ssh/<key_name>` (mode `0600`) and the public key to `~/.ssh/<key_name>.pub`, then prints the fingerprint. For example, `./scripts/restore-keys "id_ed25519"` matches `IdentityFile ~/.ssh/id_ed25519` in the example config. Use the Bitwarden item's exact name and make sure the resulting path matches your `IdentityFile`. Back up any existing keys with the same names first.

When finished, run `bw lock`, `unset BW_SESSION`, and `exit` to leave the mise shell.

### 5. Run Ansible

Once both local files are in place, run **one** command as your normal user. Skip the [keyboard](#keyboard) role for the desktop you don't use:

- Pop!_OS with COSMIC: `./setup --ansible --skip-tags gnome`
- Ubuntu with GNOME: `./setup --ansible --skip-tags pop-os`

This checks for both files, installs the required Ansible collections, and runs the playbook with the mise-installed Ansible. It does not rerun `mise install`. Ansible prompts for your sudo password.

When setup finishes, log out and back in to activate Zsh as the login shell and apply Docker group membership. Then launch WezTerm and you are ready to go.

Arguments after `--ansible` go directly to the playbook. To skip multiple roles, separate the tags with commas, for example `./setup --ansible --skip-tags gnome,git`.

### Maintainer note: switch the Git remote to SSH

This is for my own checkout. If you don't have SSH access to this repository, leave `origin` on HTTPS.

Once my SSH key is restored and Ansible has linked my SSH config, I run this from the checkout:

```bash
git remote set-url origin git@github.com:liam-od/config.git
git remote -v
```

This switches `origin` from HTTPS to SSH for future fetches and pushes. If your SSH config uses a host alias for GitHub, substitute that alias for `github.com` in the SSH URL.

### Herdr integration

After setup, run these commands as your normal user to install Herdr's Pi integration and global skill:

```bash
herdr integration install pi
npx skills add herdrdev/herdr --skill herdr -g
```

When prompted, use the recommended symlink installation. The Skills CLI keeps the canonical skill in `~/.agents/skills/` and links it into agent-specific directories where required; Pi also reads the canonical directory directly. Then restart Pi.

### Keyboard

Skip the keyboard role for the desktop you **aren't** using when you run setup:

| Desktop | Full setup | Keyboard only |
| --- | --- | --- |
| Pop!_OS with COSMIC | `./setup --ansible --skip-tags gnome` | `./setup --ansible --tags pop-os` |
| Ubuntu with GNOME | `./setup --ansible --skip-tags pop-os` | `./setup --ansible --tags gnome` |

Both roles default to Caps Lock as an extra Escape, a 180 ms repeat delay, and 125 repeats per second (an 8 ms interval).

Each role replaces the full XKB options list. Add any other mappings you want to keep to the appropriate list:

- GNOME: `keyboard_xkb_options` in `roles/gnome/defaults/main.yml`.
- COSMIC: `pop_os_keyboard_xkb_options` in `roles/pop-os/defaults/main.yml`. The defaults also set Right Alt to AltGr and Right Ctrl to Compose.

### Neovim

The Neovim 0.13 configuration is intentionally small: plugins are managed by native `vim.pack`, language servers use the native LSP client, native completion opens automatically only for server-defined trigger characters, and external tools are installed with mise. Configured servers are LuaLS, Pyright, Ansible Language Server, and Texlab. Conform handles formatting with StyLua, Ruff, prettierd, and latexindent. Tree-sitter parsers install automatically when `tree-sitter-cli` is available.

The plugin revisions in `dotfiles/.config/nvim/nvim-pack-lock.json` should be committed. Update plugins with `:lua vim.pack.update()`, review the changes, apply them with `:write`, and restart Neovim. Run `:TSUpdate` after updating nvim-treesitter.

Key mappings and useful native completion commands:

| Mapping | Action |
| --- | --- |
| `zz` | Save the current file |
| `gd` | Go to LSP definition |
| `K` | Show LSP hover documentation |
| `grr` | Find LSP references |
| `<leader>d` | Show diagnostics |
| `<C-Space>` | Request LSP completion |
| `<C-x><C-f>` | Complete a filesystem path |
| `<C-n>` / `<C-p>` | Start keyword completion or navigate the completion menu |
| `<C-y>` | Accept the selected completion |
| `<C-e>` | Dismiss the completion menu |
| `<C-s>` | Show LSP signature help |
| `<leader>f` | Format the visual selection |
| `<leader>gd` | Toggle the Git diff overlay |
| `[h` / `]h` | Move to the previous/next Git hunk |
| `<C-c>` in Visual mode | Copy to the system clipboard |
