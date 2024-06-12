Delivers a dictionary with the minimum value, the maximum value, and a randomly generated number between them:
```lua
{
	min : number,
	max : number,
	value : number
}
```

## Input Properties
```lua
{
	type : string,
	label : string,
	default : {min : number, max : number} | number, -- Values not provided default to 0
	limits : {min : number, max : number}, -- optional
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
default = 5 -- This would make the default min and max values both equal 5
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

## Precision
Dictates what the inputs should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. This value applies to both the min and max inputs.