Delivers a dictionary with the minimum value, the maximum value, and a randomly generated Vector3 value based on them:
```lua
{
	min : Vector3,
	max : Vector3,
	value : Vector3
}
```

```lua
Page:MinMaxVector3(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : {min : Vector3, max : Vector3}, -- Values not provided default to 0
	limits : {min : Vector3, max : Vector3}, -- optional
	precision : number, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local minmaxV3 = Page:MinMaxVector3({
	label = "Leaf size",
	default = {
		min = Vector3.new(10, 8, 10),
		max = Vector3.new(20, 16, 20)
	}
})
```
The delivered response for the above example, presuming the user did not enter any values, would be:
```lua
{
	min = Vector3.new(10, 8, 10),
	max = Vector3.new(20, 16, 20),
	value = Vector3.new(?, ?, ?) -- Values would be randomly generated based on the min and max values
}
```

## Default Value
The default value should be a dictionary with the keys "min" and "max" which can equal Vector3s, numbers, or dictionaries. Here are some examples:
```lua
default = {
	min = 0,
	max = 10
} -- This would make the default minimum value equal to Vector3.new(0, 0, 0) and the maximum value Vector3.new(10, 10, 10)
```
The min and max values can also be equal to dictionaries, tables, or Vector3 values. If using a dictionary, the indexes should be "x", "y" and "z".
```lua
default = {
	min = Vector3.new(1, 3, 20),
	max = {10, 5, 21}
} -- This would make the default minimum value equal to Vector3.new(1, 3, 20) and the maximum value Vector3.new(10, 5, 21)
```
These can be mixed. For example, the min value can be a number while the max is a dictionary. If no default is provided, all values will be zero.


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
minmaxV3:Hide() -- Hides the UI
minmaxV3:Show() -- Shows the UI
minmaxV3:GetValue() -> {min : Vector3, max : Vector3, value : Vector3} -- Gets the current value
minmaxV3:SetValue(value : {min : Vector3, max : Vector3}) -- Sets the current value. You can omit "min" or "max" to only change the other's value
minmaxV3:GetValueChangedSignal(_function : ({min : Vector3, max : Vector3, value : Vector3}, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metaData table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```