### Disable minimap for large file

```lua
vim.g.neominimap = {
    buf_filter = function(bufnr)
        local line_count = vim.api.nvim_buf_line_count(bufnr)
        return line_count < 4096
    end
}
```

### Always show signcolumn

```lua
vim.g.neominimap = {
    winopt = {
        signcolumn = "yes",
    }
}
```

### Integrating with [statuscol](https://github.com/luukvbaal/statuscol.nvim)

First, in the `neominimap` configuration, set `mode = "sign"` for the handlers
that you want to display in the sign column.

Set `statuscolumn` to `%!v:lua.StatusCol()` so that
statuscol will render the status column.

For example:

```lua
vim.g.neominimap = {
    auto_enable = true,
    diagnostic = {
        mode = "line",
    },
    git = {
        enabled = true,
        mode = "sign",
    },
    search = {
        enabled = true,
        mode = "sign",
    },
    winopt = function(winid)
        local ok, _ = pcall(require, "statuscol") -- Make sure statuscol is installed
        local stc = ok and "%!v:lua.StatusCol()" or ""
        return {
            stc = stc,
        }
    end,
}
```

Next, declare these two auxiliary functions:

``` lua
local function is_neominimap(arg)
    return vim.bo[arg.buf].filetype == "neominimap"
end

local function is_not_neominimap(arg)
    return not is_neominimap(arg)
end

```

Finally, use these functions to filter out segments
for normal buffers and minimap buffers.
Here is an example:

```lua
{
    "luukvbaal/statuscol.nvim",
    opts = function()
        local builtin = require("statuscol.builtin")
        return {
            setopt = true,
            relculright = true,
            segments = {
              -- These segments will be shown for normal buffers
              {
                  sign = {
                      namespace = { ".*" },
                      name = { ".*" },
                  },
                  condition = { is_not_neominimap },
              },
              {
                  text = {
                      builtin.lnumfunc,
                      " ",
                      builtin.foldfunc,
                  },
                  condition = { is_not_neominimap },
              },
              {
                  sign = {
                      namespace = { "gitsigns_" },
                  },
                  condition = { is_not_neominimap },
              },

              -- These segments will be shown for minimap buffers
              {
                  sign = {
                      namespace = { "neominimap_search" },
                      maxwidth = 1,
                      colwidth = 1, -- For more compact look
                  },
                  condition = { is_neominimap },
              },
              {
                  sign = {
                      namespace = { "neominimap_git" },
                      maxwidth = 1,
                      colwidth = 1,
                  },
                  condition = { is_neominimap },
              },
            },
        }
    end,
}
```

### Only Show Minimap During Search

Use key events to toggle the minimap window on and off during search navigation.

```lua
vim.on_key(function(char)
    if vim.fn.mode() == "n" then
        local is_search_nav_key = vim.tbl_contains({ "<CR>", "n", "N", "*", "#", "?", "/" }, vim.fn.keytrans(char))
        if is_search_nav_key then
            vim.g.neominimap_is_in_search = true
            require("neominimap").winRefresh({}, {})
        else
            vim.g.neominimap_is_in_search = false
            require("neominimap").winRefresh({}, {})
        end
    end
end, vim.api.nvim_create_namespace("auto_search_nav"))
```

Set up `neominimap` configuration like this:

```lua
vim.g.neominimap = {
    auto_enable = true,
    win_filter = function(bufnr)
        return vim.g.neominimap_is_in_search
    end,
    search = {
        enabled = true,
        mode = "line",
    },
}
```