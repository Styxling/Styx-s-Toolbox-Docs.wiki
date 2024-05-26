Delivers a Color3.

## Input Types
```lua
{
	type : string,
	label : string,
	default : Color3 | BrickColor, -- If no default value is provided, the value defaults to Color3.new(1, 1, 1)
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Color", -- This can also be "Color3" if you really want it to be
	label = "Paint Color",
	default = Color3.new(1, 0, 0)
}