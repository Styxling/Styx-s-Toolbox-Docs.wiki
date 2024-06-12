Delivers a string.

```lua
Page:String(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
Input Properties = {
	label : string,
	default :  string, -- Defaults to a blank string if no default value is provided.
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
local str = Page:String({
	label = "Text",
	default = "Hello World!"
})
```

## Limits
The min and max properties of limits constrain the length of the input. If the user attempts to input a value less than the minimum, the system will replace their input with the last valid input. If the user attempts to input a value above the maximum, it will get cut off at the same length as the maximum. The limitations are written like so:
```lua
limits = {
	min = 4, -- Note that this cannot be less than 0; attempting to set it to something negative will result in it being corrected to 0
	max = 200
}
```
You are allowed to omit "min" or "max" if you wish there to be no constraint in that direction, so to speak:
```lua
limits = {
	max = 128
}
```
You can also set limits to a number to set the max (min will default to 0):
```lua
limits = 128
```
<b>Note that there is always an absolute minimum character count of 0; the minimum value you set cannot be lower than 0.</b>

## Methods
Uses the Basic Example as reference
```lua
str:Hide() -- Hides the UI
str:Show() -- Shows the UI
str:GetValue() -> string -- Gets the current value
str:SetValue(value : string) -- Sets the current value
str:GetValueChangedSignal(_function : (string, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```