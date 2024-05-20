Delivers a number.

## Input Types
```lua
{
	type : string,
	label : string,
	default : number,
	limits : {min : number, max : number}, -- optional
	precision : number, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Number",
	label = "Seconds",
	default = 5
}
```

## Limits
The min and max properties of limits constrain both the min and max values entered by the user. These limitations are written like so:
```lua
limits = {
	min = -10,
	max = 10
}
```
You are allowed to omit "min" or "max" if you wish there to be no constraint in that direction, so to speak:
```lua
limits = {
	min = 0
}
```