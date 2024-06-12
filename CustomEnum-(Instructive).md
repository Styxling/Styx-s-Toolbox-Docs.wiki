_Also known as a Dropdown; either name can be used for the "type" property._

Delivers a dictionary:
```lua
{
	Value : string,
	Id : number
}
```
Value is equal to a string from the provided values property while Id is that string's placement in said table.

## Input Types
```lua
{
	type : string,
	values : {string},
	default : string | number, -- If no default value is provided, the value defaults to the first item in the values table.
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```

## Basic Example
```lua
{
	type = "Dropdown", -- This can also be "CustomEnum"
	values = {"North", "South", "East", "West"},
	default = 1 -- This can either be a string from the values above or a number describing the default value's position in the values table.
}
```

## Properties
type - The element type<br>
label - The display name of the element<br>
default - The default value of the element<br>
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>