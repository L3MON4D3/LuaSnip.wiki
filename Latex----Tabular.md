With this snippet you can dynamically generate a table. It contain two main
function. The first function return a snipnode which includes an insert node for
each column defined by the user. 
```lua 
table_node= function(args)
	local tabs = {}
	local count
	table = args[1][1]:gsub("%s",""):gsub("|","")
	count = table:len()
	for j=1, count do
		local iNode
		iNode = i(j)
		tabs[2*j-1] = iNode
		if j~=count then
			tabs[2*j] = t" & "
		end
	end
	return sn(nil, tabs)
end
```
The second one it is based on the `rec_ls` function from endless list entry.
```
rec_table = function ()
	return sn(nil, {
		c(1, {
			t({""}),
			sn(nil, {t{"\\\\",""} ,d(1,table_node, {ai[1]}), d(2, rec, {ai[1]})})
		}),
	});
end
```
Based on those functions, the snips will be 
```lua
s("table", {
	t"\\begin{tabular}{",
	i(1,"0"),
	t{"}",""},
	d(2, table_node, {1}, {}),
	d(3, rec, {1}),
	t{"","\\end{tabular}"}
}),
```
![Peek 2022-06-01 16-31](https://user-images.githubusercontent.com/68747055/171431041-0469ba4b-4e18-411e-8b03-d82332a41f10.gif)



