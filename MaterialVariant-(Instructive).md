Delivers the name of a MaterialVariant found in the current Roblox file/place or a blank string. The system will automatically add and remove buttons from the dropown selector for MaterialVariants as they're inserted/removed from MaterialService. If the currently selected variant is deleted, the system will return to the default value of "\<None\>" which returns a blank string.

## Input Types
```lua
{
	type : string,
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "MaterialVariant",
}
```