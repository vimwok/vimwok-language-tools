# vimwok-language-tools

Per-project Python environments and native Neovim LSP configuration.

```lua
require("nvim_language_tools").setup()
```

Requires Neovim 0.11.3+, vimwok-editor-core and the selected server definitions from nvim-lspconfig. The setup API accepts optional capabilities, schemas and an installer callback. Use `require("nvim_language_tools.python").setup()` for Python environment commands.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>ca` | n/x | Code action |
| `<leader>cr` | n | Rename symbol |
| `<leader>cd` | n | Go to definition in tab |
| `<leader>cD` | n | Go to declaration in tab |
| `<leader>ci` | n | Go to implementation in tab |
| `<leader>ct` | n | Go to type definition in tab |
| `<leader>ch` | n | Signature help |
| `<leader>cw` | n | Workspace symbols |
| `<leader>cva` | n | Detect Python environment |
| `<leader>cvc` | n | Select Python environment |
| `<leader>cvd` | n | Use system Python |
| `<leader>cvs` | n | Python environment status |
| `<leader>cvf` | n | Refresh Python environment |
| `gd` | n | Go to definition in tab |
| `gD` | n | Go to declaration in tab |
| `gri` | n | Go to implementation in tab |
| `grt` | n | Go to type definition in tab |
| `<C-LeftMouse>` | n | Go to definition in tab |
<!-- /package-keys -->
