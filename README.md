# whitebird (blackbird.nvim)



```
                 .         ▗▄▄▖  ▗▄▄▖          .
                //         ▐▌ ▐▌ ▐▌ ▐▌         \\
               //          ▐▛▀▚▖ ▐▛▀▚▖          \\
              //           ▐▙▄▞☖ ▐▙▄▞☖           \\
             //                _._                \\
          .---.              .//|\\.              .---.
________ / .-. \_________..-~ _.-._ ~-..________ / .-. \_________
         \ ._. /    H-     '--.___.--'     -H    \ ._. /
          •---•     H          [H]          H     •---•
                   _H_         _H_         _H_
                   UUU         UUU         UUU
```


A colorscheme for Neovim.

-   `whitebird`: A light theme.

## Screenshots

### whitebird

![whitebird screenshot](pictures/whitebird_ss.png)

## Installation and Usage

```lua
{
    "S-Spektrum-M/blackbird.nvim",
    event = "ColorSchemePre",
    lazy = false,
    priority = 1000,
    config = function()
        vim.cmd.colorscheme("whitebird")
    end
}
```

## Plugin Support

`blackbird.nvim` currently supports the following plugins

-   Treesitter
-   LSP Diagnostics
-   GitSigns
-   Telescope
-   NvimTree
-   Which-key
