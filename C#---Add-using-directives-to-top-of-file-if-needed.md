It is a drag to add basic using directives in csharp, let's fix that with luasnip!

This snippet requires this helper function to add the using directives. This function should be called from the luasnip pre_expand event to avoid node locations getting messed up.

```lua
---Function for luasnip to add using directives needed for snippets
---@param required_using_directive_list string|table
local function add_csharp_using_statement_if_needed(required_using_directive_list)
    if type(required_using_directive_list) == 'string' then
        local temp = required_using_directive_list
        required_using_directive_list = { temp }
    end

    local lines = vim.api.nvim_buf_get_lines(0, 0, -1, false)
    for _, line in ipairs(lines) do
        for _, using_directive in ipairs(required_using_directive_list) do
            if line:match(using_directive) ~= nil then
                table.remove(required_using_directive_list, using_directive)
            end
        end
    end

    -- Add all using directives that remain in the list to be written to top of file
    if #required_using_directive_list > 0 then
        local using_directives_to_write = {}
        for _, using_directive in ipairs(required_using_directive_list) do
            table.insert(using_directives_to_write, string.format('using %s;', using_directive))
        end
        vim.api.nvim_buf_set_lines(0, 0, 0, false, using_directives_to_write)
    end
end
```

And here are two of my snippets that use this function.

```lua
    s(
        'regex match',
        fmt(
            [[
        if(Regex.IsMatch({}, @"{}"))
        {{
            {}
        }}
        ]]   ,
            {
                i(1, '"source"'),
                i(2, '.*'),
                i(3),
            }
        ),
        {
            callbacks = {
                [-1] = {
                    -- Write needed using directives before expanding snippet so positions are not messed up
                    [events.pre_expand] = function()
                        add_csharp_using_statement_if_needed('System.Text.RegularExpressions')
                    end,
                },
            },
        }
    ),

    s(
        'regex matches',
        fmt(
            [[
        var matches = Regex.Matches({}, @"{}")
                           .Cast<Match>()
                           .Select(match => {})
                           .Distinct();
        ]]   ,
            {
                i(1),
                i(2, '.*'),
                i(3, 'match'),
            }
        ),
        {
            callbacks = {
                [-1] = {
                    -- Write needed using directives before expanding snippet so positions are not messed up
                    [events.pre_expand] = function()
                        add_csharp_using_statement_if_needed({
                            'System.Linq',
                            'System.Text.RegularExpressions',
                        })
                    end,
                },
            },
        }
    ),

```