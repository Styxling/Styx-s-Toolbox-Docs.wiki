If you want finer control over the UI the toolbox creates for you, such as the ability to set up multiple listeners for element value changes or the ability to set the element value with your own code, you'll want to use the Constructive Method for UI building. Unlike the Instructive Method, this one is more involved with more text to write in exchange for much finer control.

*Note that the Constructive Method documentation includes a page for the Frame element type which allows for easy custom UI elements to be added to the generated interface. This note was added so you wouldn't miss it.*

# Basic Example
<details>
<summary>Click to expand</summary>

```lua

local tool = {}

function tool.SaySomething(something : string)
	print(something)
end

function tool.SaySomethingALot(something : string, times : number)
	for i=1, times do
		print(something)
	end
end

local InterfaceModule = require(script.Parent.Parent:WaitForChild("Interface"))
local Interface = InterfaceModule.new(script, tool)

local Page_SaySomething = Interface:NewPage("Say Something", tool.SaySomething)
Page_SaySomething:String({
	label = "Input",
	default = "Something" -- I'm hilarious
})

local Page_SaySomethingALot = Interface:NewPage("Say Something A Lot", tool.SaySomethingALot)
local str = Page_SaySomethingALot:String({
	label = "Input",
	default = "Something A Lot" -- I'm hilarious
})
local num = Page_SaySomethingALot:Number({
	label = "Number",
	default = 5,
	limits = {
		min = 1,
		-- no maximum
	}
})

return tool
```

</details>

# Creating the UI
To create a GUI for your tool (including the buttons on the main menu) you'll first need to require the module named [Interface found in the root folder of the plugin](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki#the-toolbox-structure). From there, you'll need to use the "new" constructor to create the UI:
```lua
Interface.new(module : ModuleScript, code : {any}) -- The module argument must be the ModuleScript that is your tool. The code argument is the table of functions returned by your tool's module.
```
If you want your tool to have its very own studio widget, use the newWidget constructor instead:
```lua
Interface.newWidget(module : ModuleScript, code : {any}, dockWidgetPluginGuiInfo : DockWidgetPluginGuiInfo)
-- Note that the DockWidgetPluginGuiInfo is optional, and that only the only properties that will be used from a provided DockWidgetPluginGuiInfo object are the FloatingXSize and FloatingYSize properties.
--[[ 
	Also note that if multiple tools that use the mouse are open, mouse clicks will be detected by both tools. 
	Therefor, it is recommended that you only create independent widgets for tools that do not use mouse inputs to execute functions.
```
With a new interface created, you now can begin creating pages.


***


# Adding Pages
A page is where elements are shown as editable properties. Pages are intended for use with a single function, however there are certainly cases where it makes sense for multiple functions to be run from a single page. Tools can have as many pages as you want.

To make a page, you'll use the NewPage method of Interface:
```lua
Interface:NewPage(name : string, _function : string | (any) -> nil) -- Returns a new page class

-- Example:
local page = Interface:NewPage("Main", tool.MainFunction)
```
Creates a new Page class of the given name. The _function can be a string (representing a function returned by your tool) or a function. If nothing is provided for the _function argument, no RUN button will be added. Though that may seem like a bad thing, the Button element type exists to fill a similar purpose, allowing you to have multiple functions tied to a page.

To get an existing page we only know the name of, Interface has a getPage method:
```lua
Interface:getPage(name : string) -- Returns the page
```


***


# Using Pages
Pages are where you'll be doing the bulk of your work, as it's where you add elements, aka input fields to your interface.

## Adding Elements To Pages
Elements can be added in two ways: A type-specific constructor shown on the documentation pages linked below, or using a catch-all constructor that takes the name of the element type as its first argument:
```lua
Page:NewElement(_type : string, Data : {any})
-- _type is the name of the element type (EX: "String", "Color", "Dropdown")
-- Data is a dictionary of properties. See the pages linked below for details regarding what properties each type requires.

-- Example:
local EntityName = Page:NewElement("String", {
	label = "Entity Name",
	default = "Bobert",
	limits = {
		max = 20 -- max character length of user's input
	}
})
```

### Main Types
[Boolean](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Boolean-(Constructive)) <br>
[BrickColor](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/BrickColor-(Constructive)) <br>
[CFrame](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/CFrame-(Constructive)) <br>
[Color](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Color-(Constructive)) <br>
[Dropdown / CustomEnum](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/CustomEnum-(Constructive)) <br>
[Enum](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Constructive)) <br>
[Instances](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Constructive)) <br>
[Material](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Material-(Constructive)) <br>
[MaterialVariant](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MaterialVariant-(Constructive)) <br>
[MinMax](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMax-(Constructive)) <br>
[MinMaxSlider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxSlider-(Constructive)) <br>
[MinMaxVector2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector2-(Constructive)) <br>
[MinMaxVector3](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector3-(Constructive)) <br>
[MouseClick](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MouseClick-(Constructive)) <br>
[Number](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Number-(Constructive)) <br>
[Selection](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Selection-(Constructive)) <br>
[Slider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Slider-(Constructive)) <br>
[String](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/String-(Constructive)) <br>
[UDim](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/UDim-(Constructive)) <br>
[UDim2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/UDim2-(Constructive)) <br>
[Vector2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Vector2-(Constructive)) <br>
[Vector3](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Vector3-(Constructive)) <br>

### Cosmetic Types
[Header](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Header-(Constructive)) <br>
[Label](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Label-(Constructive)) <br>
[Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Constructive)) <br>
[Frame](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Frame-(Constructive)) <br>

### Other Types
[Button](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Button-(Constructive)) <br>

## Universal(ish) Element Input Properties

### Keys
Keys work identically to how they do in the [Instructive Method](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)

### metaData
metaData works similarly to how it does in the [Instructive Method](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys), however it is used as a return argument for the GetValueChangedSignal method of most elements. See each element's page above for details as to if this method exists and what exactly it returns.

### header
In order to place an element within a header's list of elements it can hide, the header itself can be passed along as the value of the optional "header" property.
To see code examples, visit the [Header](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Header-(Constructive)) page.

# Other Methods of Page

## RunFunction
An extremely useful method of Page that's allows you to do what the default RUN button on a page does.

```lua
Page:RunFunction(_function : string | (any) -> nil, ...)
```
Runs the provided function. If _function is a string, it will run a function from the table returned by your tool of that name. When running a function via this method, all the return values of your elements will be passed on to the function.

The ... works differently depending on if your elements use keys or not. If you DON'T use keys, any variables within ... will be tacked on to the end of the line of values passed from your element to _function as arguments. If you DO use keys, ... should instead only contain a single variable that is a dictionary containing key/value pairs you wish to override element return values with. For example:
```lua
-- Let's say I have an element that uses the key "Apples" that returns a number and an element that uses the key "Bananas" that returns a string. The user has entered 7 in the apples element and 10 in the bananas element.
Page:RunFunction(ThisIsAFunction, {Apples = 4})
-- This would do the following:
ThisIsAFunction({
	Apples = 4, -- Because we set Apples to equal 4 in our code, it overwrote the 7 returned by the apples element.
	Bananas = 10
})
```

## ShowRunButton
```lua
Page:ShowRunButton()
```
Shows the RUN button in the top-right corner of the page so long as the _function argument was set when creating the page. If you didn't set the _function argument or wish to change the value, simply set Page._function to the function of your choosing and then run the ShowRunButton method again.

## HideRunButton
```lua
Page:HideRunButton()
```
Hides the RUN button in the top-right corner of the page. Note that if your page has a MouseClick element type it will automatically hide the RUN button as the mouse will instead be what runs the _function associated with the page.

## GetPacket
```lua
function Page:GetPacket(elements : {[string] : any}) : {[string] : any}
```
Returns a dictionary. To get specific values with custom keys, send through a dictionary where the values are elements. Example:
```lua
Page:GetPacket({num = NumberElement, str = StringElement, inst = InstanceElement})
```
If no argument is passed to the GetPacket method, the method will instead get the values from all value-returning elements on your page, using their keys as the keys in the returned table.

## GetArguments
```lua
function Page:GetArguments(elements : {[string] : any}) : Tuple
```
Returns a tuple of values from a table of elements. Example:
```lua
Page:GetPacket({NumberElement, StringElement, InstanceElement})
```
If no argument is passed to the GetPacket method, the method will instead get the values from all value-returning elements on your page.

# Next Steps
You may want to pass on by the [Utility Modules](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Utility-Modules) page, but otherwise you should be ready to [test your tool](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Testing-&-Publishing).
