This is for plugin developer!

`LspUI.nvim` provides an interface for plug-in developers to register `code action` by themselves

```lua
local LspUI_register = require("LspUI.code_action.register")

-- register code action
LspUI_register.register(
    "demo",
    --- @param uri lsp.URI
    --- @param range lsp.Range
    function(uri, range)
        --- @type {title:string,action:function}[]
        local res

        -- do something

        return res
    end
)

-- unregister code action
LspUI_register.unregister("demo")
```