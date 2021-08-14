## Hint node-type with virtual text

Using `ext_opts` it's possible to add virtual text to nodes:
```lua
local types = require("luasnip.util.types")

require'luasnip'.config.setup({
	ext_opts = {
		[types.choiceNode] = {
			active = {
				virt_text = {{"●", "GruvboxOrange"}}
			}
		},
		[types.insertNode] = {
			active = {
				virt_text = {{"●", "GruvboxBlue"}}
			}
		}
	},
})
```

This adds an orange dot to the end of the line if inside a `choiceNode`, and a blue one if inside an `insertNode`:

![showcase](https://user-images.githubusercontent.com/41961280/129458121-feb6510f-bec8-4146-a22f-e559bc7b00c7.gif)