Headers are cosmetic elements that allow a visual degree of organization. Much like how the properties window of Roblox Studio has sections (Data, Tags, Attributes, etc) these headers are expanded by default but, when collapsed make all elements between themselves and the next header vanish. Unlike most other elements, headers don't return anything and thus don't pass a value as an argument argument to the parent page's associated function.

## Input Properties
```lua
{
	type : string,
	label : string
}
```

## Basic Example
```lua
{
	type = "Header",
	label = "Data"
}
```