Delivers a number. Unlike a Number element, this one has a slider as part of its UI and MUST have limits set in its input properties.

```lua
Page:Slider(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default :  number, -- If no default value is provided, this will default to 0.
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
local num = Page:Slider({
	label = "Styx's Lives",
	default = 7,
	limits = {
		min = 0,
		max = 9
	}
})
```

## Limits
The min and max properties of limits constrain both the min and max values entered by the user. These limitations are written one of two ways:
```lua
limits = {
	min = -10,
	max = 10
}
-- or 
limits = {-10, 10}
-- These will both yield the same result
```
No matter what method you use, there MUST be a minimum and maximum value. If one isn't found, the toolbox will throw an error and your tool will fail to load.

## Precision
Dictates what the inputs should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. This value applies to both the min and max inputs.

## Methods
Uses the Basic Example as reference
```lua
num:Hide() -- Hides the UI
num:Show() -- Shows the UI
num:GetValue() -> number -- Gets the current value
num:SetValue(value : number) -- Sets the current value
num:GetValueChangedSignal(_function : (number, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```