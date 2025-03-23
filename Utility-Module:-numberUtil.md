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
	-- Gets a table of numbers from a string. Note that it ignores letters and punctuation sans periods, commas, and dashes. 
	-- The function first removes all unneeded characters, then it uses string.split(result, ",") to separate the numbers by commas.
	-- Examples:
	--	Input: "0.5, 2"				Output: {0.5, 2}
	--	Input: "1,-10"				Output: {1, -10}
	--	Input: "abcd4efg, -hijk7lmnop"		Output: {4, -7} -- Letters are entirely ignored, so the dash before the 7 turns it into -7
	--	Input: "7,-9, --2"			Output: {7, -9} -- The double dashes confuse the function, so it'll end up ignoring them and the numbers tied to them
	--	Input: "1, 6.5.4"			Output: {1} -- This also trips up the system a bit because tonumber("6.5.4") returns nil

function numberUtil.getMinMax(v1 : number, v2 : number) : {min : number, max : number}
	-- Figures out which number is the max and which is the min then returns the result as a dictionary.

function numberUtil.round(x : number, precision : number) : number
	-- Returns x but rounded based on p. P represents the nearest number divisible by to round to (EX: 10, 1, 0.1, 0.001, 0.0001)
	-- This means that if p is 0.2 and x is 10.578 it will return 10.6.
	-- Note that floating point errors may occur.

-- Class constructor:
function numberUtil.new(min : number, max : number, precision : number)
	-- Creates a new number class for clamping values.
	-- All arguments are optional and will only be applied when using the clamp method below if they exist.
	-- To change the min, max, and precision values of the class post-creation, the property names are exactly as they appear in the function arguments.

	-- The class's method(s) are listed in the following section.
```

## Methods
```lua
function numberUtil:clamp(x : number) : number
	-- Method of the number class detailed in the above section.
	-- x is passed through two calculations:
		-- 1. x is rounded based on the precision number. If the precision number is 1, x will be rounded to the nearest integer. If the precision is 0.1, x will be rounded to the nearest number divisible by 0.1. If the precision is 0.02, x will be rounded to the nearest number divisible by 0.02.
		-- 2. x is constrained between the min and max values. If only the max exists, x will have no minimum value. If only the min exists, x will have no maximum value. If neither min or max exist, no constraining happens. 
	-- x post-calculations is then returned.
```

## Class Example
```lua
numberUtil = require(script.Parent.Parent.Utils.numberUtil)
newNum = numberUtil.new(0, 10, 0.1)
print(newNum:clamp(6.12314)) --> prints 6.1
print(newNum:clamp(-1.74574)) --> prints 0

newNum.min = -10
print(newNum:clamp(-3.7857)) --> prints -3.8

newNum.precision = 0.2
print(newNum:clamp(-2.14)) --> prints -2.2
```