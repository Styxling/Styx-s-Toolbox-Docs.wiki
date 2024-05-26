Returns an EnumItem.

Creates a dropdown UI containing all EnumItems in a given Enum type. If you wish to constrict the options, consider using a Dropdown argument type and then converting the return value into an EnumItem.

## Input Types
```lua
{
	type : string,
	enum : Enum,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by the GetEnumItems() method of Enum types.
	key : string -- optional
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