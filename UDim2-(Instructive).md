Delivers a UDim2.

## Input Properties
```lua
{
	type : string,
	label : string,
	default : UDim2, -- Anything not provided is replaced with a 0.
	limits : {min : UDim2, max : UDim2}, -- optional
	precision : number, -- optional
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>
```

## Basic Example
```lua
{
	type = "UDim2",
	label = "Frame Size",
	default = UDim2.new(1, 0, 1, 0)
}
```

## Limits
The min and max properties of limits can be equal to numbers or dictionaries that place constraints on each value. These limitations can be written in a variety of ways:
```lua
limits = {
	min = UDim2.new(0, 10, 0, 10),
	max = UDim2.new(0.5, 120, 0.5, 120)
}
```
```lua
limits = {
	min = { -- Every key in this must be lowercase
		x = {
			scale = 0,
			offset = 10
		},
		y = {
			scale = 0,
			offset = 10
		},
	}
	max = UDim2.new(UDim.new(0.5, 120), UDim.new(0.5, 120))
}
```
```lua
limits = {
	min = {0, 10, 0, 10}
	max = {0.5, 120, 0.5, 120}
}
```
If min or max are dictionaries, you can omit a key to remove the restriction for that axis.
```lua
limits = {
	min = { -- There is no minimum value for the offset for X and Y in this example
		x = {
			scale = 0
		},
		y = {
			scale = 0
		},
	}
	min = { -- There is no maximum value for the either the scale or offset of the Y axis
		x = {
			scale = 0.5,
			offset = 120
		},
	}
}
```

## Precision
Dictates what the inputs should be rounded to. If a precision value is 1, the associated input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. If the precision property is set to a number, both the Scale and Offset of the delivered UDim will be impacted. To impact each value independently, use a dictionary with "scale" and "offset" as keys:
```lua
precision = {
	scale = 0.1,
	offset = 10, -- Note that this value must be an integer. If an integer isn't provided, whatever is provided will be rounded to the nearest integer.
```