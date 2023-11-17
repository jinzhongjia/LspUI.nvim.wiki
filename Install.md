## Installation

- Requires neovim `nightly`

### [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
{
    "jinzhongjia/LspUI.nvim",
    branch = "main",
    event = "VeryLazy",
    config = function()
        require("LspUI").setup({
	    -- config options go here
	})
    end
}
```

### [packer.nvim](https://github.com/wbthomason/packer.nvim)

```lua
use {
        "jinzhongjia/LspUI.nvim",
	branch = 'main',
        config = function()
            require("LspUI").setup({
		-- config options go here
	    })
        end
    }
```