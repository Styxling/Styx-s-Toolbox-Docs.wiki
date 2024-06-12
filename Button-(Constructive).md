Does not deliver anything and instead serves to expand the functionality of your tools.

```lua
Page:Label(Data : InputProperties) -- Returns an element class
```

## InputProperties
```lua
Input Properties = {
	label : string,
	_function : string | (any) -> nil,
	color : Color3, -- optional; defaults to Color3.fromRGB(0, 162, 255) and describes the button's background color
	textColor : Color3, -- optional; defaults to Color3.fromRGB(255, 255, 255)
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any} -- optional
}
```
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local button = Page:Button({
	label = "Say Something Funny!", -- Keep this relatively short
	_function = function()
		print('Something Funny!') -- Please laugh; my sense of humor is all I have left
	end
})
```
Pressing the above button in the UI would cause "Something Funny!" to be printed in Roblox Studio's output.

## _function
The function executed when the button is pressed. The values returned by your other elements will be passed along to the function.

You can also set _function to a string to execute a function returned by the tool; this is useful if you store the instructions for your buttons in a different module from the rest of your tool's code.
```lua
-- Let's say I want this function to be what the button runs
function Tool.Run(input : string)
	print(input)
end
```
```lua
-- This is what the setup would look like
Page:Button({
	label = "Run a thing",
	_function = "Run"
})
Page:String({ -- This element's value will get passed on to any functions run from the UI
	label = "Input",
	default = "Hello World!"
})
```
By using multiple buttons, you can run several different functions from one page/set of elements.

## color & textColor
color sets the background color of the button. textColor sets the text's color.

## Extending Functionality
You can set up your own listeners by accessing the Button property of the return value from the constructor. You can even replicate the behavior of the _function property if you utilize Page's methods.

Let's start with a basic example of this expanded functionality:
```lua
-- Assume a variable named "Page" exists
local newButton = Page:Button({
	text = "Explode World",
	color = Color3.new(1, 0, 0)
})

newButton.Button.Activated:Connect(function() -- You can also use the usual MouseButton1Down or whatever other methods of TextButton that you want since you're directly referencing a TextButton
	newButton.Text = "KABOOM!"
	for i=1, 3 do
		newButton.TextColor3 = Color3.new(1, 0, 0)
		newButton.TextColor3 = Color3.new(1, 1, 1)
		task.wait(0.2)
		newButton.TextColor3 = Color3.new(1, 1, 1)
		newButton.TextColor3 = Color3.new(1, 0, 0)
		task.wait(0.2)
	end
	newButton.Text = "Explode World"
end)
```

Time for another example that will this time replicate the behavior of the _function property:
```lua
-- Assume a variable named "Page" exists
local newButton = Page:Button({
	text = "Run Function"
})

newButton.Button.Activated:Connect(function()
	Page:RunFunction(Page.module.Run)
	-- Page.module is equal to the return value of your tool's module.
	-- Page.module.Run is therefor equal to a function named "Run"

	-- By using the RunFunction method, we have the toolbox gather the return values from all elements on the page and pass them on to Page.module.Run
end)

-- This example works the exact same way as setting the button up like:
local newButton = Page:Button({
	text = "Run Function",
	_function = "Run"
})
```

## Methods
Uses the Basic Example as reference
```lua
button:Hide() -- Hides the UI
button:Show() -- Shows the UI
button:SetFunction(_function : () -> nil | nil) -- Sets the function run by clicking the button to whatever you want. You can set it to nil to make the button do nothing.
button:GetFunction() : () -> nil -- Gets the function that'll be run by clicking the button if one has been set.
button:SetBackgroundColor(color : Color3) -- Sets the button's background color
button:SetTextColor(textColor : Color3) -- Sets the button's text color
button:GetText() : string -- Gets the button's text
button:SetText(text : string) -- Sets the button's text
button:GetValueChangedSignal(_function : (boolean, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the button's text is changed. Sends the new value, the element's label text, and the metaData table if one exists for the element.
```