Does not deliver anything and instead serves to expand the functionality of your tools.

## Input Types
```lua
{
	type : string,
	label : string,
	color : Color3, -- optional
	textColor : Color3, -- optional
	_function : () -> nil
}
```

## Basic Example
```lua
{
	type = "Button",
	label = "Say Something Funny!", -- Keep this relatively short
	_function = function()
		print('Something Funny!') -- Please laugh; my sense of humor is all I have left
	end
}
```
Pressing the button in the UI would cause "Something Funny!" to be printed in the output.

## _function
The function executed when the button is pressed. The values returned by your other argument input fields will be passed along to the function.

You can also set _function to a string to execute a function returned by the tool; this is only really useful if you store the instructions for your buttons in a different module from the rest of your tool's code.
```lua
-- Let's say I want this function to be what the button runs
function Tool.Run(input : string)
	print(input)
end
```
```lua
-- This is what the setup would look like
{
	type = "Button",
	label = "Run a thing",
	_function = "Run"
}
{ -- This argument's value will get passed on to any functions run from the UI
	type = "String",
	label = "Input",
	default = "Hello World!"
}
```
This allows you to run multiple different functions from one set of arguments.

## color & textColor
color sets the background color of the button. textColor sets the text's color.