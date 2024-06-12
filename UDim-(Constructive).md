Delivers a UDim (Scale and Offset).

```lua
Page:UDim(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : UDim, -- Anything not provided is replaced with a 0.
	limits : {min : UDim, max : UDim}, -- optional
	precision : {scale : number, offset : number}, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local udim = Page:UDim({
	label = "Frame Size",
	default = UDim.new(0.5, 10)
})
```

## Limits
The min and max properties of limits can be equal to numbers or dictionaries that place constraints on each value. These limitations can be written in a variety of ways:
```lua
limits = {
	min = UDim.new(0, 10),
	max = UDim.new(0.5, 120)
}
```
```lua
limits = {
	min = { -- Every key in this must be lowercase
		scale = 0,
		offset = 10
	}
	max = UDim.new(0.5, 120)
}
```
```lua
limits = { -- This also works
	min = {0, 10} -- Scale, Offset
	max = {0.5, 120} -- Scale, Offset
}
```
If min or max are dictionaries, you can omit a key to remove the restriction for that axis.
```lua
limits = {
	min = { -- There is no minimum value for the offset
		scale = 0
	}
	min = { -- There is no maximum value for the scale
		offset = 120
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

## Methods
Uses the Basic Example as reference
```lua
udim:Hide() -- Hides the UI
udim:Show() -- Shows the UI
udim:GetValue() -> UDim -- Gets the current value
udim:SetValue(value : UDim) -- Sets the current value
udim:GetValueChangedSignal(_function : (UDim, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```