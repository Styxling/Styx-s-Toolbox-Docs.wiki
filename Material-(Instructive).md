Creates an [Enum element](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Instructive)), setting the Enum elements's "enum" input property to Enum.Material.

Delivers a Material (EnumItem).

## Input Properties
```lua
{
	type : string,
	label : string,
	default : EnumItem | string, -- If no default value is provided, the value defaults to the first item in the table returned by Enum.Material:GetEnumItems()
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
	type = "Material",
	label = "Material"
	default = "SmoothPlastic" -- This can also be an enum value such as Enum.Material.Metal.
}
```