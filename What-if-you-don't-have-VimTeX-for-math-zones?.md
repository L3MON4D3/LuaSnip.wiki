If you aren't using LaTeX or want to be independent from the `in_mathzone()` function of VimTeX, then you might find the below suggestion helpful. You can also hook it to your snippets for `markdown` as well, not just for `.tex`.  

```
-- This module contains functions to check if the cursor is in a particular environment
local M = {}

-- Get the current line number and column
local function get_cursor_pos()
    local cursor = vim.api.nvim_win_get_cursor(0)
    -- vim API returns 0-based column, so we need to add 1
    return cursor[1], cursor[2] + 1
end

-- Search for start and end patterns around the cursor
local function search_pair(env_name, current_row)
    local buffer_line_count = vim.api.nvim_buf_line_count(0)

    -- Define regular expressions for start and end patterns
    local start_pattern = "\\start" .. env_name
    local end_pattern = "\\stop" .. env_name

    local start_pos, end_pos = nil, nil

    -- Search upwards for the start pattern
    for line_num = current_row, 1, -1 do
        local line = vim.api.nvim_buf_get_lines(0, line_num - 1, line_num, false)[1]
        if line:find(start_pattern) then
            start_pos = line_num
            break
        end
    end

    -- Search downwards for the end pattern
    for line_num = current_row, buffer_line_count do
        local line = vim.api.nvim_buf_get_lines(0, line_num - 1, line_num, false)[1]
        if line:find(end_pattern) then
            end_pos = line_num
            break
        end
    end

    return start_pos, end_pos
end

-- Check if the cursor is inside a given environment
local function in_env(env_name)
    local current_row, _ = get_cursor_pos()
    local start_pos, end_pos = search_pair(env_name, current_row)

    if start_pos and end_pos then
        return current_row >= start_pos and current_row <= end_pos
    end
    return false
end

-- Function to identify math zones in a line
local function find_math_zones(line)
    local math_patterns = {
        "%$%$.+%$%$", -- $$...$$
        "\\\\%[.+\\\\%]", -- \[...\]
        "\\\\%(.+\\\\%)", -- \( ... \)
        "%$[^$]+%$", -- inline math $...$
    }
    local math_zones = {}
    for _, pattern in ipairs(math_patterns) do
        local s, e = 1, 1
        while s do
            s, e = string.find(line, pattern, e)
            if s then
                table.insert(math_zones, {start = s, stop = e})
                e = e + 1
            end
        end
    end
    return math_zones -- = { { start = 1, stop = 16 }, { start = 18, stop = 33 }, ... }
end

-- Check if the cursor is inside a math zone
function M.is_mathzone()
    -- Get the cursor position
    local current_row, current_col = get_cursor_pos()

    -- Get the content of the current line
    local line = vim.api.nvim_buf_get_lines(0, current_row - 1, current_row, false)[1]

    -- Find the math zones in the line
    local math_zones = find_math_zones(line)

    for _, zone in ipairs(math_zones) do
        -- Check if the cursor is inside a math zone
        if current_col >= zone.start and current_col <= zone.stop then
            return true
        end
    end

    return false
end

-- Specific environment checks
M.in_text = function() return in_env("text") and not M.math_mode() end
M.in_math = function() return in_env("formula") end
M.in_tikz = function() return in_env("tikzpicture") end
M.in_bullets = function() return in_env("itemize") or in_env("enumerate") end
M.in_MPcode = function() return in_env("MPcode") end
M.math_mode = function() return M.is_mathzone() or M.in_math() end

return M

```

Next, test it with:

```
    -- Assumming that you have a directory called `TEX` containing `conditions.lua` under the `lua` one.
    local tex = require("TEX.conditions")

    autosnippet({ trig='//', name='fraction', dscr="fraction (general)"},
    fmta([[
    \frac{<>}{<>} <>
    ]],
    { i(1), i(2), i(0) }),
    { condition = tex.math_mode }),

```