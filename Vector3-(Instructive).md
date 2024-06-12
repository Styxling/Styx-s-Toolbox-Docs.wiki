Delivers a Vector3.

## Input Properties
```lua
{
	type : string,
	label : string,
	default : Vector3, -- Anything not provided is replaced with a 0.
	limits : {min : Vector3, max : Vector3}, -- optional
	precision : number, -- optional
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>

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

## Precision
Dictates what the inputs should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. This value applies to all axis.