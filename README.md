## Platform support

The automated installation is tested on Ubuntu 24.04 or later running the GNOME desktop environment.

Unsupported system? At least the dotfiles probably work.

## Setup

Clone the repository, then edit `dotfiles/.config/mise/config.toml` to choose your tools and versions (keep `ansible-core`). Prepare the local files described below, then run:

```bash
./setup
```

`setup` installs mise if missing, symlinks its global configuration without overwriting an existing config, installs the required Ansible collections, runs `mise install`, and runs the Ansible playbook. Requires `curl` and CA certificates for the mise download; prompts for your sudo password. Git preserves the script's executable permission—no `.sh` extension is needed.

When setup finishes, log out and back in to activate Zsh as the login shell and apply Docker group membership. Then launch WezTerm and you are ready to go.

Extra arguments go directly to Ansible, for example `./setup --skip-tags git`. The mise config symlink is owned by `setup`, not an Ansible role.

### Herdr integration

After setup, run these commands as your normal user to install Herdr's Pi integration and global skill:

```bash
herdr integration install pi
npx skills add herdrdev/herdr --skill herdr -g
```

When prompted, use the recommended symlink installation. The Skills CLI keeps the canonical skill in `~/.agents/skills/` and links it into agent-specific directories where required; Pi also reads the canonical directory directly. Then restart Pi.

### Keyboard

GNOME keyboard defaults are defined in `roles/gnome/defaults/main.yml`:

```yaml
keyboard_xkb_options:
  - caps:escape
keyboard_repeat_interval: 8
keyboard_repeat_delay: 180
```

Change `caps:escape` to another XKB option, such as `caps:swapescape`, or use an empty list (`[]`) to leave Caps Lock without a custom mapping. The configured list replaces the user's existing GNOME XKB options.

### Neovim

The Neovim 0.12 configuration is intentionally small: plugins are managed by native `vim.pack`, language servers use the native LSP client, native completion opens automatically only for server-defined trigger characters, and external tools are installed with mise. Configured servers are LuaLS, Pyright, Ansible Language Server, and Texlab. Conform handles formatting with StyLua, Ruff, prettierd, and latexindent. Tree-sitter parsers install automatically when `tree-sitter-cli` is available.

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

## Config

Before running the playbook, create your local Git identity file:

```bash
cp host_vars/localhost.yml.example host_vars/localhost.yml
```

Then set your name and email in `host_vars/localhost.yml`. This file is ignored by Git.

Create your personal SSH configuration from the example:

```bash
cp dotfiles/.ssh/config.example dotfiles/.ssh/config
```

Edit it with your hosts and identities. Ansible symlinks it to `~/.ssh/config`, and the source file is ignored by Git.

### Restore private files with Bitwarden

Store `localhost.yml` and `config` as attachments on a uniquely named Secure Note, such as `Config`. Log in once per machine, then unlock the vault in each terminal session:

```bash
bw login
export BW_SESSION="$(bw unlock --raw)"
bw sync
```

From the repository root, restore both files with:

```bash
./scripts/restore-config "<item_name>"
```

The script requires one exact item match and one of each expected attachment, then installs both files with mode `0600`.

Restore a Bitwarden SSH Key item to `~/.ssh/<key_name>` and its public key to the matching `.pub` file:

```bash
./scripts/restore-keys "<key_name>"
```

The script prints the restored key's fingerprint. Closing the terminal clears `BW_SESSION`; use `bw lock` to invalidate it immediately.
