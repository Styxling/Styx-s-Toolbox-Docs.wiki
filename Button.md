Does not deliver anything and instead serves to expand functionality of your tools.

## Input Types
```lua
{
	type : string,
	label : string,
	color : Color3, -- optional
	textColor : Color3, -- optional
	_function : () -> nil,
	key : string -- optional, unused
}
```

## Basic Example
```lua
{
	type = "Button",
	label = "Say Something Funny!", -- Keep this relatively short
	_function = function()
		print('Something Funny!') -- Please laugh my sense of humor is all I have left
	end
}
```
Pressing the button in the UI would cause "Something Funny!" to be printed in the output.

## _function
The function executed when the button is pressed. If you wish for it to execute a function in your tool while still having all the argument data sent to the function set _function to be a string of the function's name.
```lua
-- Let's say I want this function to be what the button runs
function Tool.Run(argument : string)
	print(argument)
end
```
```lua
-- This is what the setup would look like
{
	type = "Button",
	label = "Run a thing",
	_function = "Run"
}
```
This allows you to run multiple different functions from one set of arguments.

## color & textColor
color sets the background color of the button. textColor sets the text's color.