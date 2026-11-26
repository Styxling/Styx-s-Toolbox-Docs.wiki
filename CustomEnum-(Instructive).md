_Also known as a Dropdown; either name can be used for the "type" input property._

Delivers a dictionary:
```lua
{
	Value : string,
	Id : number
}
```
Value is equal to a string from the provided values property while Id is that string's placement in said table.

## Input Properties
```lua
{
	type : string,
	values : {string},
	default : string | number, -- If no default value is provided, the value defaults to the first item in the values table.
	sortOrder : Enum.SortOrder, -- optional; Defines if the order of the values will be displayed as they are in the table or in alphabetical order. Defaults to Enum.SortOrder.Name
	maxItemsDisplayed : number, -- optional; Maximum number of items displayed in the dropdown menu at one time, clamped between 2 and 7. Having fewer items than this will still result in a smaller dropdown menu, and having more will cause the dropdown menu to be scroll-able.
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>

## Basic Example
```lua
{
	type = "Dropdown", -- This can also be "CustomEnum"
	values = {"North", "South", "East", "West"},
	default = 1 -- This can either be a string from the values above or a number describing the default value's position in the values table.
}
```