Delivers a dictionary with the minimum value, the maximum value, and a randomly generated number between them:
```lua
{
	min : number,
	max : number,
	value : number
}
```

```lua
Page:MinMaxSlider(Data : InputProperties) -- Constructor method of Page
```
Unlike the MinMax element type, the MinMaxSlider element includes two sliders that allow the user to change the min and max values rather than text boxes.

## Input Properties
```lua
InputProperties = {
	label : string,
	default : {min : number, max : number} | number, -- Values not provided default to 0
	limits : {min : number, max : number},
	precision : number, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local minmax = Page:MinMaxSlider({
	label = "Iterations",
	default = {
		min = 5,
		max = 10
	},
	limits = {
		min = 0,
		max = 20
	}
})
```
The delivered response for the above example, presuming the user did not enter any values, would be:
```lua
{
	min = 5,
	max = 10,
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

## Methods
Uses the Basic Example as reference
```lua
minmax:Hide() -- Hides the UI
minmax:Show() -- Shows the UI
minmax:GetValue() -> {min : number, max : number, value : number} -- Gets the current value
minmax:SetValue(value : {min : number, max : number}) -- Sets the current value. You can omit "min" or "max" to only change the other's value
minmax:GetValueChangedSignal(_function : ({min : number, max : number, value : number}, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```