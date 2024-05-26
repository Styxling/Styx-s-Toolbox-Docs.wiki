Delivers a boolean (true/false).

## Input Types
```lua
{
	type : string,
	label : string,
	default : boolean, -- If no default is provided, the value will default to "false"
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Boolean",
	label = "Activated",
	default = true
}