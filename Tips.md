## Inlay Hint filter

you can choose the filetypes which enable inlay_hint,like this:

```lua
local LspUI = require("LspUI")

LspUI.setup({
    inlay_hint = {
        filter = {
            blacklist = { "zig" },
            -- you also can use white list
            -- whitelist = { "lua" }, 
        },
    },
})
```
