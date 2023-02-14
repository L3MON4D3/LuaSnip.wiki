This page collects various tips for UltiSnips who want to quickly migrate to LuaSnip.
The aim is to have all the relevant information in the same place,
so that UltiSnips users can quickly get started with LuaSnip.
More advanced features of LuaSnip,
such as Lua snippets,
are not covered.


## UltiSnips features that are currently not supported

- Evaluation using backticks (``) ([DOC/LOADERS](https://github.com/L3MON4D3/LuaSnip/blob/master/DOC.md#snipmate))

(Note that this list may not be complete.)


## Install

Install the plugin following the [README](https://github.com/L3MON4D3/LuaSnip#install).

To load snippets in a format similar to UltiSnips' snippets, you want to use the [SnipMate-like loader](https://github.com/L3MON4D3/LuaSnip#add-snippets):

```lua
require("luasnip.loaders.from_snipmate").lazy_load()
```

By default, the snippets should be placed in a directory named `snippets` in your `runtimepath` (see `:help runtimepath`).
You can also specify a custom path:

```lua
require("luasnip.loaders.from_snipmate").lazy_load( paths = { "./my-snippets" } })
```

Here `./` specifies a path relative to `$MYVIMRC`.
See [DOC/LOADERS](https://github.com/L3MON4D3/LuaSnip/blob/master/DOC.md#loaders) for more information.


## Keymaps

Again, refer to the [README](https://github.com/L3MON4D3/LuaSnip#keymaps).
The last two keymaps in the example (for `<C-E>`) are not necessary for a basic UltiSnips-like setup.

For a "supertab"-like setup with `nvim-cmp`, see [`nvim-cmp`'s wiki](https://github.com/hrsh7th/nvim-cmp/wiki/Example-mappings#luasnip) (click on "Show config" under **luasnip**).