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

## Methods
Uses the Basic Example as reference
```lua
button:Hide() -- Hides the UI
button:Show() -- Shows the UI
button:SetFunction(_function : (any) -> nil | nil) -- Sets the function run by clicking the button to whatever you want. You can set it to nil to make the button do nothing.
button:GetFunction() : (any) -> nil -- Gets the function that'll be run by clicking the button if one has been set.

button:SetBackgroundColor(backgroundColor : Color3) -- Sets the button's background color
button:SetText(text : string) -- Sets the button's text
button:SetTextColor(textColor : Color3) -- Sets the button's text color

button:GetBackgroundColor() : Color3 -- Gets the button's background color
button:GetText() : string -- Gets the button's text
button:GetTextColor() : Color3 -- Gets the button's text color

button:GetValueChangedSignal(_function : (string, string, {any}, string) -> nil,) : RBXScriptConnection -- Sets up a custom listener that fires when the button's Text, TextColor3, BackgroundColor3, or Function is changed. Sends the new value, the element's label text, the metaData if any exists for the element, and the name of the property that changed.
```