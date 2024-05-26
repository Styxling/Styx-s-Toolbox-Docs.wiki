Delivers a Vector3.

```

## Input Types
```lua
{
	type : string,
	label : string,
	default : Vector3,
	limits : {min : Vector3, max : Vector3}, -- optional
	precision : number, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Vector3",
	label = "Size",
	default = Vector3.new(2, 4, 6)
}
```

## Limits
The min and max properties of limits can be equal to numbers or dictionaries that place constraints on each axis. These limitations can be written in a variety of ways:
```lua
limits = {
	min = Vector3.new(1, 2, 3),
	max = Vector3.new(14, 15, 16)
}
```
```lua
limits = {
	min = 0, -- The x, y, and z values will have a minimum possible value of 0
	max = Vector3.new(14, 15, 16)
}
```
```lua
limits = {
	min = { -- This is simply another way you can enter these values.
		x = 1,
		y = 2,
		z = 3
	},
	max = 20 -- The x, y, and z values will have a maximum possible value of 20
}
```
If min or max are dictionaries, you can omit a key to remove the restriction for that axis.
```lua
limits = {
	min = {
		x = 1,
		z = 3
	},
	max = {
		x = 14,
		y = 15
	}
}
```
In the above example, the Y axis has no lower bound and the Z axis has no upper bound.