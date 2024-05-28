Creates an [Enum argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Instructive)), setting the Enum argument type's "enum" property to Enum.Material.

Delivers a Material (EnumItem).

## Input Types
```lua
{
	type : string,
	label : string,
	default : EnumItem | string, -- If no default value is provided, the value defaults to the first item in the table returned by Enum.Material:GetEnumItems()
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Material",
	label = "Material"
	default = "SmoothPlastic" -- This can also be an enum value such as Enum.Material.Metal.
}
```