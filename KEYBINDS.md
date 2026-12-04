# Keybind Cheatsheet

Prime-inspired setup. Leader = `Space`.

---

# Neovim

## Files & search (Telescope)

| Key | Action |
|---|---|
| `<leader>pf` | Find files |
| `<C-p>` | Git files |
| `<leader>pg` | Live grep (refines as you type) |
| `<leader>ps` | Grep with prompt (one-shot string) |
| `<leader>pws` | Grep word under cursor |
| `<leader>pWs` | Grep WORD under cursor |
| `<leader>pb` | Open buffers (most-recent first) |
| `<leader>pr` | Recent files (cwd) |
| `<leader>vh` | Help tags |
| `<leader>K` | Search keymaps |
| `<leader>?` | Buffer-local keymaps (which-key) |
| `<leader>pv` | Open netrw |
| `<leader><leader>` | Last buffer |

Inside any picker: `<C-j>`/`<C-k>` move, `<CR>` open, `<C-v>` vsplit, `<C-x>` split,
`<C-t>` tab, `<C-u>`/`<C-d>` scroll preview, `<Esc>` close.

## LSP (buffer-local when attached)

| Key | Action |
|---|---|
| `gd` | Go to definition |
| `K` | Hover info |
| `<C-h>` (insert) | Signature help |
| `<leader>vca` | Code action |
| `<leader>vrr` | References |
| `<leader>vrn` | Rename |
| `<leader>vws` | Workspace symbol |
| `<leader>vd` | Diagnostic float |
| `[d` / `]d` | Prev / next diagnostic (Neovim core, not mapped here) |
| `<leader>zig` | Restart LSP |
| `<leader>cm` | Open Mason |
| `<leader>f` | Format buffer (conform) |

## Git

| Key | Action |
|---|---|
| `<leader>gs` | Git status (fugitive) |
| `<leader>gg` | Lazygit in new tmux window |
| `gu` / `gh` | Diffget ours / theirs |
| `<leader>p` | Push (in fugitive index) |
| `<leader>P` | Pull --rebase (in fugitive index) |

### Hunks (gitsigns)

| Key | Action |
|---|---|
| `]c` / `[c` | Next / prev hunk |
| `<leader>ghs` | Stage hunk — press again on a staged sign to unstage |
| `<leader>ghr` | Reset hunk (or selection in visual) |
| `<leader>ghp` | Preview hunk |
| `<leader>ghS` / `<leader>ghR` | Stage / reset whole buffer |
| `<leader>ghb` | Blame line (full) |
| `<leader>ghB` | Toggle inline line-blame |
| `<leader>ghd` / `<leader>ghD` | Diff vs index / HEAD~ |
| `ih` (text object) | Select current hunk (`dih`, `vih`) |

## Tests & debugging

| Key | Action |
|---|---|
| `<leader>tr` | Run nearest test |
| `<leader>td` | Debug nearest test |
| `<leader>ts` | Run whole suite |
| `<leader>ta` | Run all tests in cwd |
| `<leader>tv` | Toggle test summary |
| `<leader>to` | Open test output |
| `<leader>tf` | Plenary test file |
| `<leader>tt` | Toggle Trouble |
| `[t` / `]t` | Prev / next Trouble item |
| `<F8>` | DAP continue |
| `<F10>` / `<F11>` / `<F12>` | Step over / into / out |
| `<leader>b` / `<leader>B` | Toggle / conditional breakpoint |
| `<leader>dr` | Toggle DAP repl |
| `<leader>ds` / `<leader>dS` | Toggle stacks / scopes |
| `<leader>dw` / `<leader>db` | Toggle watches / breakpoints |
| `<leader>dc` | Toggle console |

## Claude Code

| Key | Action |
|---|---|
| `<leader>ac` | Toggle Claude |
| `<leader>af` | Focus Claude |
| `<leader>ar` / `<leader>aC` | Resume / Continue |
| `<leader>ab` | Add buffer to Claude |
| `<leader>as` (visual) | Send selection |
| `<leader>aa` / `<leader>ad` | Accept / deny diff |

## Harpoon

| Key | Action |
|---|---|
| `<leader>h` / `<leader>H` | Add / prepend file |
| `<C-e>` | Toggle quick menu |
| `<M-1>`…`<M-4>` | Jump to slot 1–4 |

## Editing

| Key | Action |
|---|---|
| `<C-s>` | Save (any mode) |
| `<leader>qq` / `<leader>q!` | Save+quit all / force quit |
| `<leader>y` / `<leader>Y` | Yank to clipboard / line |
| `<leader>p` (visual) | Paste without overwriting register |
| `<leader>d` | Delete to void |
| `<leader>s` | Find/replace word under cursor |
| `<leader>x` | `chmod +x %` |
| `J` (normal) | Join lines, cursor stays |
| `J` / `K` (visual) | Move selection down / up |
| `<` / `>` (visual) | Indent left/right (stay selected) |
| `=ap` | Indent paragraph |
| `<C-d>` / `<C-u>` | Half-page down/up (centered) |
| `n` / `N` | Search next/prev (centered) |
| `]q` / `[q` | Next / prev quickfix |
| `<leader>k` / `<leader>j` | Next / prev loclist |
| `gco` / `gcO` | Comment line below / above |
| `<C-c>` (insert) | Esc |
| `Q` | Disabled (was Ex mode) |

## Go snippets

| Key | Inserts |
|---|---|
| `<leader>ee` | `if err != nil { return err }` |
| `<leader>ef` | `if err != nil { log.Fatalf(...) }` |
| `<leader>el` | `if err != nil { logger.Error(...) }` |
| `<leader>ea` | `assert.NoError(err, "")` |

## Completion (nvim-cmp)

| Key | Action |
|---|---|
| `<C-n>` / `<C-p>` | Next / prev item |
| `<C-y>` | Confirm |
| `<C-Space>` | Trigger completion |

## Snippets (LuaSnip)

| Key | Action |
|---|---|
| `<C-l>` | Expand / jump forward |
| `<C-b>` | Jump back |
| `<C-E>` | Cycle choice node |

## UI / windows

| Key | Action |
|---|---|
| `<C-f>` | tmux-sessionizer in new window |
| `<C-h/j/k/l>` | vim-tmux-navigator (pane ↔ tmux) |
| `<leader>u` | Toggle Undotree |
| `<leader>zz` / `<leader>zZ` | Zen mode / fancier Zen |
| `<leader>ca` | Make it rain (cellular automaton) |
| `<leader>lt` | Lazy plugin manager |

## User commands

| Command | Action |
|---|---|
| `:Tokyo` | Tokyonight Night colorscheme |
| `:Rose` | Rose-pine Moon colorscheme |
| `:Mason` | Mason package UI |
| `:Lazy` | Lazy plugin UI |
| `:Trouble` | Diagnostics list |

---

# Tmux (prefix `Ctrl-B`)

## Windows & sessions

| Key | Action |
|---|---|
| `prefix c` | New window |
| `prefix 1-9` | Jump to window |
| `prefix n` / `p` | Next / prev window |
| `prefix b` | Last window |
| `prefix s` | List sessions |
| `prefix (` / `)` | Prev / next session |
| `prefix d` | Detach |

## Panes

| Key | Action |
|---|---|
| `prefix v` / `\|` | Split left/right |
| `prefix -` | Split top/bottom |
| `Ctrl-h/j/k/l` | Move between panes + nvim splits |
| `prefix h/j/k/l` | Move within tmux only |
| `prefix x` | Kill pane |
| `prefix Arrow` | Resize pane (repeatable) |

## Custom bindings

| Key | Action |
|---|---|
| `prefix Space` | Which-key menu |
| `prefix H` | Cheatsheet popup |
| `prefix a` | Claude Code scratchpad popup |
| `prefix r` | Reload tmux config |
| `prefix I` / `U` | Install / update plugins (tpm) |
| `prefix D` | Open TODO.md / study guide |
| `prefix S` / `R` | Save / restore sessions (resurrect) |
| `prefix Ctrl-F` | tmux-sessionizer |

## Claude Code agents

Cross-project agent picker (tmux-claude-session-manager). Reads
`claude agents --json`, so it sees every running agent, not just ones
started from here. Distinct from `prefix a`, which is a single pinned
scratchpad session.

| Key | Action |
|---|---|
| `prefix y` | Launch / reattach an agent for the current directory |
| `prefix u` | Open the picker (status: working / waiting / idle) |
| `Enter` | Jump to the highlighted agent |
| `Ctrl-x` | Kill the highlighted agent |

## Agent status

Claude Code hooks mark sessions in the status bar: red `●` needs you, blue `○`
working, green `✓` finished and not yet seen. Markers appear on window tabs and
in the session list on the top row. Clients under 150 columns show only the
session list on that row.

A session's background in that list shows how recently any of its windows had
output: bright blue under 5 minutes, muted blue under 30 minutes, faint under
2 hours, none after that. The solid green pill is the session you're in.

| Key | Action |
|---|---|
| `Alt-n` | Go to the latest session that needs you or finished unseen; repeat to walk back through the others |
| Click a session in the status bar | Focus the kitty tab showing it, otherwise switch this client to it |
| Right-click a session in the status bar | Agent menu for that session |
| `Alt-m` or `prefix A` | Agent menu for the current session |

The agent menu lists each Claude agent with its title, last ping (reason and
time) and subagents. Pick an agent to jump to it, or a subagent to read its
transcript in a popup: `q` closes a finished one, `Ctrl-c` then `q` a live one.

## Session bookmarks

Four slots (H/J/K/L), not shown in the status bar. An `HJKL` indicator appears
while `prefix m` waits for a slot key.

| Key | Action |
|---|---|
| `prefix m h/j/k/l` | Set / toggle slot |
| `prefix m m` | Clear all (with confirm) |
| `prefix m Esc` | Cancel set mode |
| `Alt-h/j/k/l` | Go to slot H/J/K/L (no prefix) |

## Copy mode

| Key | Action |
|---|---|
| `prefix [` | Enter copy mode |
| `v` | Start selection |
| `y` | Yank to clipboard (via `clip`: pbcopy on macOS, wl-copy on Wayland) |
| `prefix ?` | Built-in key list |

---

# tmux-sessionizer

Auto-restores saved sessions on first launch after reboot.

| Key | Context | Action |
|---|---|---|
| `Ctrl-F` | zsh / tmux | fzf project picker |
| `<C-f>` | nvim | fzf project picker |
| `ts` | zsh alias | Same |

---

# Anywhere

| Command | Action |
|---|---|
| `cheatsheet` | Show this reference (any terminal) |
