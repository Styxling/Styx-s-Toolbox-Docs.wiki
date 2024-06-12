Delivers a Vector3.
```lua
Page:Vector3(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : Vector3, -- Values not provided default to 0
	limits : {min : Vector3, max : Vector3}, -- optional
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
local V3 = Page:Vector3({
	label = "Size",
	default = Vector3.new(2, 4, 6)
})
```

## Default Value
The default value can be a Vector3, a number, a dictionary, or a table. Here are some examples:
```lua
default = Vector3.new(1, 2, 3)
--
default = {1, 2, 3}
--
default = {x = 1, y = 2, z = 3} -- Omitted values will be set to 0
--
-- The above 3 examples will all yield the same result
--
default = 1 -- This will create a value of Vector3.new(1, 1, 1)
```

## Limits
The min and max values can also be equal to tables, or Vector3 values. If using a table, you can use "x", "y", and "z" as indexes or simply put the numbers in the numerical order you wish them to be in.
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

## Methods
Uses the Basic Example as reference
```lua
V3:Hide() -- Hides the UI
V3:Show() -- Shows the UI
V3:GetValue() -> Vector3 -- Gets the current value
V3:SetValue(value : Vector3) -- Sets the current value
V3:GetValueChangedSignal(_function : (Vector3, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```