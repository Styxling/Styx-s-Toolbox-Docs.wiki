Delivers a dictionary with the minimum value, the maximum value, and a randomly generated Vector2 value based on them:
```lua
{
	min : Vector2,
	max : Vector2,
	value : Vector2
}
```

## Input Properties
```lua
{
	type : string,
	label : string,
	default : {min : Vector2, max : Vector2}, -- If a default value is missing, the value will default to 0. 
	limits : {min : Vector2, max : Vector2}, -- optional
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
	type = "MinMaxVector2",
	label = "Plane size",
	default = {
		min = Vector2.new(12, 12),
		max = Vector2.new(32, 32)
	}
}
```
The delivered response for the above example, presuming the user did not enter any values, would be:
```lua
{
	min = Vector2.new(12, 12),
	max = Vector2.new(32, 32),
	value = Vector2.new(?, ?) -- Values would be randomly generated based on the min and max values
}
```

## Default Value
The default value should be a dictionary with the keys "min" and "max" which can equal Vector2s, numbers, or dictionaries. Here are some examples:
```lua
default = {
	min = 0,
	max = 10
} -- This would make the default minimum value equal to Vector2.new(0, 0) and the maximum value Vector2.new(10, 10)
```
The min and max values can also be equal to tables, or Vector2 values. If using a table, you can use "x" and "y" as indexes or simply put the numbers in the numerical order you wish them to be in.
```lua
default = {
	min = Vector2.new(1, 3),
	max = {10, 5} -- This could also be written as {x=10, y=3}, but the two methods SHOULD NEVER be mixed.
} -- This would make the default minimum value equal to Vector2.new(1, 3) and the maximum value Vector2.new(10, 5)
```
These can be mixed. For example, the min value can be a number while the max is a dictionary. If no default is provided, all values will be zero.


## Limits
The min and max properties of limits can be equal to numbers or dictionaries that place constraints on each axis. These limitations are written exactly like the default value.
```lua
limits = {
	min = Vector2.new(1, 2),
	max = Vector2.new(14, 15)
}
```
```lua
limits = {
	min = 0, -- The x, y, and z values will have a minimum possible value of 0
	max = Vector2.new(14, 15)
}
```
```lua
limits = {
	min = { -- This is simply another way you can enter these values.
		x = 1,
		y = 2
	},
	max = 20 -- The x, y, and z values will have a maximum possible value of 20
}
```
If min or max are dictionaries, you can omit a key to remove the restriction for that axis.
```lua
limits = {
	min = {
		x = 1,
	},
	max = {
		y = 15
	}
}
```
In the above example, the Y axis has no lower bound and the X axis has no upper bound.

## Precision
Dictates what the inputs should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. This value applies to all axis.