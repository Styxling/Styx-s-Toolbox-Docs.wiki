Delivers a number.

```lua
Page:Number(Data : InputProperties) -- Constructor method of Page
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default :  number, -- If no default value is provided, this will default to 0.
	limits : {min : number, max : number}, -- optional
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
local num = Page:Number({
	label = "Explosions",
	default = 5
})
```

## Limits
The min and max properties of limits constrain both the min and max values entered by the user. These limitations are written one of two ways:
```lua
limits = {
	min = -100,
	max = 200
}
-- or 
limits = {-100, 200}
-- These will both yield the same result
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
num:Hide() -- Hides the UI
num:Show() -- Shows the UI
num:GetValue() -> number -- Gets the current value
num:SetValue(value : number) -- Sets the current value
num:GetValueChangedSignal(_function : (number, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```