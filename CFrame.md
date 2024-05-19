Delivers a CFrame value.

## Input Types
```lua
{
	type : string,
	label : string,
	default : CFrame | Vector3,
	limits : {min : Vector3, max : Vector3}, -- optional
	precision : number, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "CFrame",
	label = "Position",
	default = CFrame.new(0, 0, 0)
}
```
The default value can also be written as a Vector3.