If you want finer control over the UI the toolbox creates for you, such as the ability to set up multiple listeners for argument value changes or the ability to set the argument value from your tool, you'll want to go with the Constructive Method. Unlike the Instructive Method, this one is more involved.

*Note that the Constructive Method documentation includes a page for the Frame argument type which allows for easy custom UI elements to be added to the generated interface.*

# Creating the UI
To create a GUI for your tool (including the buttons on the main menu) you'll first need to require the module named Interface found in the root folder of the plugin. From there, you'll need to use the "new" constructor to create the UI:
```lua
Interface.new(module : ModuleScript) -- The module argument must be the module that is your tool.
```
With a new interface created, you now can begin creating pages.

# Creating pages
A page is where arguments are shown as editable properties. Pages are intended for use with a single function, however there are certainly cases where it makes sense for multiple functions to be run from a single page.

```lua
Interface:addPage(name : string, _function : string | (any) -> nil)
```
Creates a new Page class of the given name. The _function can be a string (representing a function returned by your tool) or a function. If nothing is provided for the _function argument, no RUN button will be added. Though that may seem like a bad thing, the Button argument type exists to fill a similar purpose, allowing you to have multiple functions tied to a page.

```lua
Interface:getPage(name : string)
```
Returns a Page class of the given name if one exists.

```lua
Builder:RunFunction(_function : string, ...)
```
Runs a function of the following name in your tool. The ... will be passed on to the function.

# Page class methods
```lua
Page:GetArgument(name : string)
```
Returns an argument with the given name if one exists. To be clear: this is not for getting argument types but rather an argument you created with one of the argument creation methods seen below.

```lua
Page:GetPacket(args : {[string] : any})
```
Generates a packet which is a dictionary where the values are taken from arguments you've created and provided to the method.
```lua
local packet = Page:GetPacket({
	name = NameArgument, -- NameArgument is an element/argument type created with the method Page:String()
	color = ColorArgument -- ColorArgument is an element/argument type created with the method Page:Color()
})

-- The above would return something like
{
	name = "Some text",
	color = Color3.new(1, 1, 1)
}
```
If you'd rather have the values numerically indexed, you can do that as well:
```lua
local packet = Page:GetPacket({
	NameArgument, -- NameArgument is a variable equal to the return value from running Page:String()
	ColorArgument -- ColorArgument is a variable equal to the return value from running Page:Color()
})

-- The above would return something like
{
	[1] = "Some text",
	[2] = Color3.new(1, 1, 1)
}
```

# Adding arguments to pages (Page class methods continued)
Argument elements can be added in two ways: An element-specific constructor shown on the documentation pages linked below, or using a catch-all constructor that takes the name of the argument type as its first argument:
```lua
Page:MakeArg(_type : string, Data : {any})
-- _type is the name of the argument type (EX: "String", "Color", "Dropdown")
-- Data is a dictionary of properties. See the pages linked below for details regarding what properties each type requires.

-- Example:
local EntityName = Page:MakeArg("String", {
	label = "Entity Name",
	default = "Bobert",
	limits = {
		max = 20 -- max character length of user's input
	}
})
```

## Main Types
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

## Cosmetic Types
[Header](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Header-(Constructive)) <br>
[Label](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Label-(Constructive)) <br>
[Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Constructive)) <br>
[Frame](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Frame-(Constructive)) <br>

## Other Types
[Button](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Button-(Constructive)) <br>