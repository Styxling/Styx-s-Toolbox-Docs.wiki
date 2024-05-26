Delivers a CFrame value.

## Input Types
```lua
{
	type : string,
	label : string,
	default : CFrame | Vector3, -- If no default value is provided, this will default to CFrame.new(0, 0, 0)
	key : string -- optional
}
```
Unlike other number-based argument types, the CFrame type cannot have its value restricted in any way. This was done for various reasons, but what's important is that you can easily create a restricted CFrame value by combining the outputs of two Vector3 argument types, one for position and the other for orientation.

## Basic Example
```lua
{
	type = "CFrame",
	label = "Position",
	default = CFrame.new(0, 0, 0) -- Can also be a Vector3 value
}
```