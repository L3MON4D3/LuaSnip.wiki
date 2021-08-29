## ChoiceNode-Popup

![showcase](https://user-images.githubusercontent.com/41961280/131256798-d1da1654-b53f-4eb9-9d79-9ea95eda79c5.gif)
```lua
local current_win
function choice_popup(choiceNode)
	-- schedule to run after cursor is positioned correctly.
	vim.schedule(function()
		local buf = vim.api.nvim_create_buf(false, true)
		local buf_text = {}
		for _, node in ipairs(choiceNode.choices) do
			vim.list_extend(buf_text, node:get_docstring())
		end
		vim.api.nvim_buf_set_text(buf, 0,0,0,0, buf_text)
		local w, h = vim.lsp.util._make_floating_popup_size(buf_text)
		current_win = vim.api.nvim_open_win(buf, false, {
			-- open one row beneath cursor.
			relative = "cursor", width=w, height=h, row = 1, col = 0, style="minimal"})
	end)
end

function choice_popup_close()
	if current_win then
		-- force-close current choice popup.
		vim.api.nvim_win_close(current_win, true)
	end
end

vim.cmd([[
augroup choice_popup
au!
au User LuasnipChoiceNodeEnter lua choice_popup(require("luasnip").session.event_node)
au User LuasnipChoiceNodeLeave lua choice_popup_close()
au User LuasnipChangeChoice lua choice_popup_close() choice_popup(require("luasnip").session.event_node)
augroup END
]])
```

This makes use of the nodeEnter/Leave/ChangeChoice events to show available choices (This is more of a POC, the pum doesn't move upon inserting text, it's not really possible to discern the choices, nested choiceNodes don't reopen the window of the outer choice upon leaving the inner,...).
