One of the key features of the toolbox is its built-in interface and ability to construct an interface for your tools. Of the two methods to achieve this, the Instructive Method is fairly simple at the cost of allowing less control over the interface after it has been generated.

To start, create a table inside the value returned by your module named "GUI". In here is where we'll put the instructions. The contents of this table must follow a very specific format which we'll now be going over.

# The basics
For each function you want your tool to have, create a new table inside the GUI table. It needs to contain 3 pieces of data: The text to display in the interface, the name of the function in the tool (EX: function module.Main() -> "Main") and a table containing argument information. Each argument type has its own required pieces of data and has its own page in this wiki, but we'll be using the "Number" type for this example.
```lua
{ -- This table goes directly into the table named "GUI". The order you put these tables in changes the order they'll appear in the Toolbox's UI.
	label = "A Function", 
	functionName = "Main", 
	arguments = {
		{ -- This table is an argument
			type = "Number", -- The type of argument
			label = "Count", -- What the argument will appear labeled as in the UI
			default = 3 -- The default value. This is always optional
		},
		{ -- This table is another argument
			type = "Number",
			label = "AnotherVariable",
			default = 1
		},
	}
}
```
The toolbox would use the information in the above example to create a button labeled "A Function" that would take the user to a page containing two properties ("Count" and "AnotherVariable"), and a RUN button. When the RUN button is clicked, the function in the associated tool named "Main" will be run. The arguments, in this case, will be passed in the order provided.

## Removing the run button.
If you don't want the default run button, you may remove it by adding the noRunButton property and setting it to true. Note that if you have a MouseClick argument type in your arguments then the run button will be hidden anyway as the system will instead run the function when the user clicks their mouse. For more info on why you may wish to omit the run button, visit the Button argument page linked on the page listing arguments. (See sidebar)

```lua
{
	label = "A Function", 
	functionName = "Main",
	noRunButton = true,
	arguments = {
	-- Input arguments here
	}
}
```
___
# Arguments
In order for the toolbox to build your UI, it needs to know what data to send to a function. This is where the "arguments" table comes in. You can find a list of argument types and their documentation at the bottom of this page.

Arguments will be delivered in the order you have them in the "arguments" table _unless_ you use **keys**.

## Keys
Lets say you have a lot of arguments to pass, and you don't want your functions to look like
```lua
function TreeMaker2.Generate(Branches, Height, HeightDecrease, Height_Is_Percent, Rotation, Width, WidthDecrease, Iterations, LeafWidth, LeafSize, Bark, Leaves)
```
You may want to consider using keys. Keys are a property of a button that changes how the argument values are passed to your functions.
```lua
{
	label = "A Function", 
	functionName = "Main", 
	arguments = {
		{
			type = "Number",
			label = "Count",
			default = 3,
			key = "count"
		},
		{
			type = "Number",
			label = "Another Variable",
			default = 1,
			key = "another" -- The key can be whatever you want it to be
		},
	}
}
```
Now when we run the associated function we send a single argument to it that we'll be calling a packet. The packet for the example about would look like so:
```lua
Packet = {
	count = 3,
	another = 1
}
```
Now the example function from the start of this section can look like
```lua
function TreeMaker2.Generate(packet)
```

**Note that if ANY arguments have keys, the toolbox will use the packet system for the function. Any arguments without keys will be found via their numerical index.**
<br>Tip: Using custom lua types can help you keep track of what key/value pairs a packet will contain.

## runOnChange
The runOnChange property can be given to an argument and allows your tool to receive live updates for changes made to an argument's value in the UI.
```lua
runOnChange : (any)
```
When an argument's value is changed (EX: the user changes a number) runOnChange will executed and have the argument's new value sent as the only argument.

# Argument Types
Check each page to know what properties must be provided and what properties are optional. There's a lot you can do with these arguments, such as setting limits to many number-based types or setting a maximum length to the string argument. 

Some argument types will return single results while others will return a dictionary containing multiple pieces of data, such as Dropdown and MinMaxVector3, while something like MouseClick changes the trigger for executing functions.

This part of the documentation only applies if you're having the toolbox build you a UI based on instructions. If you want to have more control over the UI and access to some additional functionality at the cost of needing to do things more manually, you'll want to visit Argument Types (Constructive)

## Main Types
[Boolean](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Boolean) <br>
BrickColor <br>
[CFrame](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/CFrame) <br>
Color <br>
Dropdown / CustomEnum <br>
Enum <br>
[Instances](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances) <br>
Material <br>
MaterialVariant <br>
[MinMax](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMax) <br>
[MinMaxSlider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxSlider) <br>
[MinMaxVector2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector2) <br>
[MinMaxVector3](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector3) <br>
MouseClick <br>
[Number](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Number) <br>
[Selection](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Selection) <br>
[Slider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Slider) <br>
String <br>
UDim <br>
UDim2 <br>
Vector2 <br>
Vector3 <br>

## Cosmetic Types
[Header](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Header) <br>
Label <br>
Line <br>

## Other Types
Button <br>
Output <br>