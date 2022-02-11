Got a cool or useful snippet that you'd like to ~show off~ share with the community?  
Do it here! Make sure to include a short description to find snippets for a specific filetype. Other users will also surely appreciate a short explaination of that weird pattern or the 100-line dynamicNode you used ;)

## Latex - Endless list
```lua
local rec_ls
rec_ls = function()
	return sn(nil, {
		c(1, {
			-- important!! Having the sn(...) as the first choice will cause infinite recursion.
			t({""}),
			-- The same dynamicNode as in the snippet (also note: self reference).
			sn(nil, {t({"", "\t\\item "}), i(1), d(2, rec_ls, {})}),
		}),
	});
end

...

s("ls", {
	t({"\\begin{itemize}",
	"\t\\item "}), i(1), d(2, rec_ls, {}),
	t({"", "\\end{itemize}"}), i(0)
})
```

This snippet first expands to
```latex
\begin{itemize}
	\item $1
\end{itemize}
```
upon jumping into the `dynamicNode` and changing the choice, another `dynamicNode` (and with it, `\item`) will be inserted.
As the `dynamicNode` is recursive, it's possible to insert as many `\item`s' as desired.

![ls_showcase](https://user-images.githubusercontent.com/41961280/139741702-51f38302-0d6a-4b94-9cd4-ac39bbe364b1.gif)

(The gif also showcases Luasnips ability to preserve input to collapsed choices!)
## All - Pairs
```lua
local function char_count_same(c1, c2)
	local line = vim.api.nvim_get_current_line()
	-- '%'-escape chars to force explicit match (gsub accepts patterns).
	-- second return value is number of substitutions.
	local _, ct1 = string.gsub(line, '%'..c1, '')
	local _, ct2 = string.gsub(line, '%'..c2, '')
	return ct1 == ct2
end

local function even_count(c)
	local line = vim.api.nvim_get_current_line()
	local _, ct = string.gsub(line, c, '')
	return ct % 2 == 0
end

local function neg(fn, ...)
	return not fn(...)
end

local function part(fn, ...)
	local args = {...}
	return function() return fn(unpack(args)) end
end

-- This makes creation of pair-type snippets easier.
local function pair(pair_begin, pair_end, expand_func, ...)
	-- triggerd by opening part of pair, wordTrig=false to trigger anywhere.
	-- ... is used to pass any args following the expand_func to it.
	return s({trig = pair_begin, wordTrig=false},{
			t({pair_begin}), i(1), t({pair_end})
		}, {
			condition = part(expand_func, part(..., pair_begin, pair_end))
		})
end

...
-- these should be inside your snippet-table.
pair("(", ")", neg, char_count_same),
pair("{", "}", neg, char_count_same),
pair("[", "]", neg, char_count_same),
pair("<", ">", neg, char_count_same),
pair("'", "'", neg, even_count),
pair('"', '"', neg, even_count),
pair("`", "`", neg, even_count),
```

These snippets make use of the expand-condition to only trigger if a closing end of the pair is missing (lots of false positives and negatives, eg. if the closing part from a paren higher up in the text is on the current line, but it works more oft than not).  
Another nice thing is using a function to create similar snippets.

## All - Insert space when the next character after snippet is a letter
```lua
  s("mk", {
    t("$"), i(1), t("$")
  },{
    callbacks = {
      -- index `-1` means the callback is on the snippet as a whole
      [-1] = {
        [events.leave] = function ()
          vim.cmd([[
            autocmd InsertCharPre <buffer> ++once lua _G.if_char_insert_space()
          ]])
        end
      }
    }
  }),
```
```lua
_G.if_char_insert_space = function ()
  if string.find(vim.v.char, "%a") then
    vim.v.char = " " .. vim.v.char
  end
end
```
This snippet has the following behavior after expansion: `|` represents the cursor
- `$|$` jump -> `$$|` insert any letter -> `$$ a`
  - `$$|` insert anything else -> `$$.`

see `:h InsertCharPre` if you want to understand how it works.

## Python - function definition with dynamic virtual text
The following snippet expands to a function definition in Python and has `choiceNode`s for if a return declaration should be used and what doc-string to use:
* None.
* Single line.
* Multiline with `Args`/`Returns`.

The `choiceNode` of the doc-string is manipulated to show different virtual text for the different choices to make it easy to now which one your in. This way of doing it is a sort of prototype and will be easier in the future. See discussion on #291.

The full snippet can be improved a lot to for example add the correct arguments from the function to the mulitline doc-string automatically.

```lua
local ls = require('luasnip')
local s = ls.snippet
local i = ls.insert_node
local t = ls.text_node
local c = ls.choice_node
local sn = ls.snippet_node
local isn = ls.indent_snippet_node
local fmt = require('luasnip.extras.fmt').fmt
local types = require("luasnip.util.types")
local events = require("luasnip.util.events")

local function node_with_virtual_text(pos, node, text)
    local nodes
    if node.type == types.textNode then
        node.pos = 2
        nodes = {i(1), node}
    else
        node.pos = 1
        nodes = {node}
    end
    return sn(pos, nodes, {
        callbacks = {
            -- node has pos 1 inside the snippetNode.
            [1] = {
                [events.enter] = function(nd)
                    -- node_pos: {line, column}
                    local node_pos = nd.mark:pos_begin()
                    -- reuse luasnips namespace, column doesn't matter, just 0 it.
                    nd.virt_text_id = vim.api.nvim_buf_set_extmark(0, ls.session.ns_id, node_pos[1], 0, {
                        virt_text = {{text, "GruvboxOrange"}}
                    })
                end,
                [events.leave] = function(nd)
                    vim.api.nvim_buf_del_extmark(0, ls.session.ns_id, nd.virt_text_id)
                end
            }
        }
    })
end

local function nodes_with_virtual_text(nodes, opts)
    if opts == nil then
        opts = {}
    end
    local new_nodes = {}
    for pos, node in ipairs(nodes) do
        if opts.texts[pos] ~= nil then
            node = node_with_virtual_text(pos, node, opts.texts[pos])
        end
        table.insert(new_nodes, node)
    end
    return new_nodes
end

local function choice_text_node(pos, choices, opts)
    choices = nodes_with_virtual_text(choices, opts)
    return c(pos, choices, opts)
end

local ct = choice_text_node

ls.snippets = {
    python = {
        s('d', fmt([[
            def {func}({args}){ret}:
                {doc}{body}
        ]], {
            func = i(1),
            args = i(2),
            ret = c(3, {
                t(''),
                sn(nil, {
                    t(' -> '),
                    i(1),
                }),
            }),
            doc = isn(4, {ct(1, {
                t(''),
                -- NOTE we need to surround the `fmt` with `sn` to make this work
                sn(1, fmt([[
                """{desc}"""

                ]], {desc = i(1)})),
                sn(2, fmt([[
                """{desc}

                Args:
                {args}

                Returns:
                {returns}
                """

                ]], {
                    desc = i(1),
                    args = i(2),  -- TODO should read from the args in the function
                    returns = i(3),
                })),
            }, {
                texts = {
                    "(no docstring)",
                    "(single line docstring)",
                    "(full docstring)",
                }
            })}, "$PARENT_INDENT\t"),
            body = i(0),
        })),
    },
}
```

![luasnip_choicenode](https://user-images.githubusercontent.com/23341710/153564260-da5b932f-f5cd-41b0-bec9-046d06787a80.gif)
