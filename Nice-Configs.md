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

## Imitate vscodes' behaviour for nested placeholders

```lua
local util = require("luasnip.util.util")

require'luasnip'.config.setup({
	parser_nested_assembler = function(_, snippet)
		local select = function(snip, no_move)
			snip.parent:enter_node(snip.indx)
			-- upon deletion, extmarks of inner nodes should shift to end of
			-- placeholder-text.
			for _, node in ipairs(snip.nodes) do
				node:set_mark_rgrav(true, true)
			end

			-- SELECT all text inside the snippet.
			if not no_move then
				vim.api.nvim_feedkeys(
					vim.api.nvim_replace_termcodes("<Esc>", true, false, true),
					"n",
					true
				)
				local pos_begin, pos_end = snip.mark:pos_begin_end()
				util.normal_move_on(pos_begin)
				vim.api.nvim_feedkeys(
					vim.api.nvim_replace_termcodes("v", true, false, true),
					"n",
					true
				)
				util.normal_move_before(pos_end)
				vim.api.nvim_feedkeys(
					vim.api.nvim_replace_termcodes("o<C-G>", true, false, true),
					"n",
					true
				)
			end
		end
		function snippet:jump_into(dir, no_move)
			if self.active then
				-- inside snippet, but not selected.
				if dir == 1 then
					self:input_leave()
					return self.next:jump_into(dir, no_move)
				else
					select(self, no_move)
					return self
				end
			else
				-- jumping in from outside snippet.
				self:input_enter()
				if dir == 1 then
					select(self, no_move)
					return self
				else
					return self.inner_last:jump_into(dir, no_move)
				end
			end
		end
		-- this is called only if the snippet is currently selected.
		function snippet:jump_from(dir, no_move)
			if dir == 1 then
				return self.inner_first:jump_into(dir, no_move)
			else
				self:input_leave()
				return self.prev:jump_into(dir, no_move)
			end
		end
		return snippet
	end
})
```

The main reason for this not being the default is that it
- requires a lot of modification to the resulting snippets
- Doesn't work perfectly(yet): if the entire placeholder is replaced, the nested tabstops won't be skipped.

Example with `"test: ${1: this is ${2:nested} ${3:text}} ${4:yay!}"`:
![showcase](https://user-images.githubusercontent.com/41961280/134727915-931a62de-a74b-452e-8d33-a028c16cdd40.gif)

## Only jump in the current snippet
A slight change to the recommended nvim-cmp [setup](https://github.com/hrsh7th/nvim-cmp/wiki/Example-mappings#luasnip) where we replace `luasnip.expand_or_jumpable()` with `luasnip.expand_or_locally_jumpable()` to only jump to a snippet field if we are currently in a snippet.
example setup:
```lua
cmp.setup({

  -- ... Your other configuration ...

  mapping = {

    -- ... Your other mappings ...

    ["<Tab>"] = cmp.mapping(function(fallback)
      if cmp.visible() then
        cmp.select_next_item()
      elseif luasnip.expand_or_locally_jumpable() then
        luasnip.expand_or_jump()
      elseif has_words_before() then
        cmp.complete()
      else
        fallback()
      end
    end, { "i", "s" }),
  }
}
```
## Split up snippets by filetype, load on demand and reload after change (first iteration)

The general idea is to make use of the `__index`-metamethod to populate the snippet-table
lazily: luasnip will access a `ls.snippets.<filetype>`, which will trigger the `__index`
if the key does not yet exist (eg. if there aren't any snippets for that filetype),
which will then load the appropriate files.

```lua
local luasnip = require("luasnip")

function _G.snippets_clear()
	for m, _ in pairs(luasnip.snippets) do
		package.loaded["snippets."..m] = nil
	end
	luasnip.snippets = setmetatable({}, {
		__index = function(t, k)
			local ok, m = pcall(require, "snippets." .. k)
			if not ok and not string.match(m, "^module.*not found:") then
				error(m)
			end
			t[k] = ok and m or {}

			-- optionally load snippets from vscode- or snipmate-library:
			--
			-- require("luasnip.loaders.from_vscode").load({include={k}})
			-- require("luasnip.loaders.from_snipmate").load({include={k}})
			return t[k]
		end
	})
end

_G.snippets_clear()

vim.cmd [[
augroup snippets_clear
au!
au BufWritePost ~/.config/nvim/lua/snippets/*.lua lua _G.snippets_clear()
augroup END
]]

function _G.edit_ft()
	-- returns table like {"lua", "all"}
	local fts = require("luasnip.util.util").get_snippet_filetypes()
	vim.ui.select(fts, {
		prompt = "Select which filetype to edit:"
	}, function(item, idx)
		-- selection aborted -> idx == nil
		if idx then
			vim.cmd("edit ~/.config/nvim/lua/snippets/"..item..".lua")
		end
	end)
end

vim.cmd [[command! LuaSnipEdit :lua _G.edit_ft()]]
```

This assumes that snippets for each filetype are only saved as modules in `~/.config/nvim/lua/snippets/<filetype>.lua`, i.e. `~/.config/nvim/lua/snippets/all.lua` should contain

```lua
local s = require("luasnip").snippet
-- more requires

local snippets = {
	-- snippets as usual
}

return snippets
```
The command `LuaSnipEdit` allows the user to edit the snippets for any of the used filetypes. An autocommand is used to clear the `snippets` table and force a reload when a snippet file is saved.


### Caveats:
- Files are sourced on demand, depending on the setup this might happend after the first keystroke or when trying to expand a snippet.
- Because of this errors are not shown immediately after opening a buffer.
- If the snippet file for a filetype does not exists `require` (or `pcall`?) hangs noticibly for a split second.
- Has to be adapted for autosnippets.
