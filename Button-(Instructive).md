Does not deliver anything to the parent page's associated function and instead serves to expand the functionality of your tools.

## Input Properties
```lua
{
	type : string,
	label : string,
	color : Color3, -- optional
	textColor : Color3, -- optional
	_function : string | () -> nil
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
Pressing the above button in the UI would cause "Something Funny!" to be printed in Roblox Studio's output.

## _function
The function executed when the button is pressed. The values returned by the parent page's other elements will be passed along to the function, making buttons work identically to the "RUN" button but allowing for pages to have more than one associated function.

You can also set _function to a string to execute a function returned by the tool; this is useful if you store the instructions for your buttons in a different module from the rest of your tool's code.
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
{ -- This element's value will get passed on to any functions run from the UI
	type = "String",
	label = "Input",
	default = "Hello World!"
}
```
By using multiple buttons, you can run several different functions from one page and one set of elements.

## color & textColor
color sets the background color of the button. textColor sets the text's color.