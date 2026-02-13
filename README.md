# blazin-g.nvim

A Neovim plugin that opens [blazing](https://github.com/willothy/blazing) (`g` command) in a floating window.

## Requirements

- [blazing](https://github.com/willothy/blazing) (`cargo install blazing`)

## Installation

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "krzmknt/blazin-g.nvim",
  config = function()
    require("blazin-g").setup()
    vim.keymap.set("n", "<C-g>", require("blazin-g").open, { noremap = true, silent = true })
  end,
}
```

## Configuration

```lua
require("blazin-g").setup({
  cmd = "g",            -- command to run (default: "g")
  width_ratio = 0.95,   -- floating window width ratio (default: 0.95)
  height_ratio = 0.95,  -- floating window height ratio (default: 0.95)
  border = "rounded",   -- border style (default: "rounded")
})
```
