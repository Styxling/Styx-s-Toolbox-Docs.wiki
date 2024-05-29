Delivers a number. Unlike a Number argument type, this one has a slider as part of its UI and MUST have limits set in its properties.

## Input Types
```lua
{
	type : string,
	label : string,
	default : number, -- If no default is provided, this will be set to 0.
	limits : {min : number, max : number},
	precision : number, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Slider",
	label = "Parts",
	default = 0,
	limits = {
		min = -10,
		max = 10
	}
}
```
The limits are required for this type; if both min and max are not present, the system will throw an error and fail to load your tool!

## Precision
Dictates what the input should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value.