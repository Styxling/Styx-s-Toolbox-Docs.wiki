Headers are cosmetic arguments that allow a visual degree of organization. Much like how the properties window of Roblox Studio has sections (Data, Tags, Attributes, etc) these headers are expanded by default but, when collapsed make all arguments between themselves and the next header vanish. Unlike most other argument types, headers don't return anything and thus don't pass an argument to the tool.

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