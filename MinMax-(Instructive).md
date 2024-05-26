Delivers a dictionary with the minimum value, the maximum value, and a randomly generated number between them:
```lua
{
	min : number,
	max : number,
	value : number
}
```

## Input Types
```lua
{
	type : string,
	label : string,
	default : {min : number, max : number},
	limits : {min : number, max : number}, -- optional
	precision : number, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "MinMax",
	label = "Distance",
	default = {
		min = 0,
		max = 100
	}
}
```
The delivered response for the above example, presuming the user did not enter any values, would be:
```lua
{
	min = 0,
	max = 100,
	value = ? -- Is randomly generated based on the min and max values
}
```

## Default Value
The default value should be a dictionary with the keys "min" and "max", however you can also enter a single number if you want the two to be equal:
```lua
default = 5 -- This would make the default minimum value equal 5 and the maximum value equal to 5 as well
```

## Limits
The min and max properties of limits constrain both the min and max values entered by the user. These limitations are written exactly like the default value.
```lua
limits = {
	min = -100,
	max = 200
}
```
You are allowed to omit "min" or "max" if you wish there to be no constraint in that direction, so to speak:
```lua
limits = {
	min = 0
}
```