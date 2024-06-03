# numberUtil

To access from your tool's top-level module:
```lua
script.Parent.Parent.Utils.numberUtil
```

A module used by all number-related interfaces for managing clamping and precision (rounding).
Because of that, this may be a bit less useful to you.

## Functions:
```lua
function numberUtil.getNumbersFromString(_string : string) : {number}
	-- Gets a table of numbers from a string. Non-digits, dashes, and commas are ignored.

function Number.getMinMax(v1 : number, v2 : number) : {min : number, max : number}
	-- Figures out which number is the max and which is the min then returns the result as a dictionary.

function Number.new(min : number, max : number, precision : number)
	-- Creates a new number class for clamping values.
	-- All arguments are optional and will only be applied when using the clamp method below if they exist.
```

## Methods
```lua
function Number:clamp(x : number) : number
	-- Method of the number class detailed in the above section.
	-- x is passed through two calculations:
		-- 1. x is rounded based on the precision number. If the precision number is 1, x will be rounded to the nearest integer. If the precision is 0.1, x will be rounded to the nearest number divisible by 0.1. If the precision is 0.02, x will be rounded to the nearest number divisible by 0.02.
		-- 2. x is constrained between the min and max values. If only the max exists, x will have no minimum value. If only the min exists, x will have no maximum value. If neither min or max exist, no constraining happens. 
	-- x post-calculations is then returned.
```