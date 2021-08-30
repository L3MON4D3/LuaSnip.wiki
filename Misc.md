## ChoiceNode-Popup

![showcase](https://user-images.githubusercontent.com/41961280/131256798-d1da1654-b53f-4eb9-9d79-9ea95eda79c5.gif)
```lua
local function window_for_choiceNode(choiceNode)
	local buf = vim.api.nvim_create_buf(false, true)
	local buf_text = {}
	for _, node in ipairs(choiceNode.choices) do
		vim.list_extend(buf_text, node:get_docstring())
	end
	vim.api.nvim_buf_set_text(buf, 0,0,0,0, buf_text)
	local w, h = vim.lsp.util._make_floating_popup_size(buf_text)

	-- shows window at beginning of choiceNode.
	return vim.api.nvim_open_win(buf, false, {
		relative = "win", width=w, height=h, bufpos = choiceNode.mark:pos_begin_end(), style="minimal"})
end

local current_win = nil
function choice_popup(choiceNode)
	-- build stack for nested choiceNodes.
	if current_win then
		vim.api.nvim_win_close(current_win.win_id, true)
	end
	current_win = {
		win_id = window_for_choiceNode(choiceNode),
		prev = current_win,
		node = choiceNode
	}
end

function update_choice_popup(choiceNode)
	vim.api.nvim_win_close(current_win.win_id, true)
	current_win.win_id = window_for_choiceNode(choiceNode)
end

function choice_popup_close()
	vim.api.nvim_win_close(current_win.win_id, true)
	current_win = current_win.prev
	if current_win then
		-- reopen window further down in the stack.
		current_win.win_id = window_for_choiceNode(current_win.node)
	end
end

vim.cmd([[
augroup choice_popup
au!
au User LuasnipChoiceNodeEnter lua choice_popup(require("luasnip").session.event_node)
au User LuasnipChoiceNodeLeave lua choice_popup_close()
au User LuasnipChangeChoice lua update_choice_popup(require("luasnip").session.event_node)
augroup END
]])
```
This makes use of the nodeEnter/Leave/ChangeChoice events to show available choices.
