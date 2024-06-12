Returns an EnumItem.

Creates a dropdown UI containing all EnumItems in a given Enum type. If you wish to constrict the options, consider using a Dropdown element and then converting the return value into an EnumItem.

## Input Types
```lua
{
	type : string,
	label : string, -- optional; if no label is provided, a name will be gotten from the enum value (EX: Enum.Material -> "Material")
	enum : Enum,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by the GetEnumItems() method of Enum types.
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```

## Basic Example
```lua
{
	type = "Enum",
	enum = Enum.RejectCharacterDeletions, -- This has the items "Enabled", "Disabled", and "Default"
	default = "Default" -- This can also be an enum value such as Enum.RejectCharacterDeletions.Enabled.
}
```

## Properties
type - The element type<br>
label - The display name of the element<br>
default - The default value of the element<br>
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>