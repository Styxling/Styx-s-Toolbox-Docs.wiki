One of the key features of the toolbox is that it can generate UIs for your tools as needed and pass on data to your functions. There are two ways to tell the toolbox what it needs to build for your interface:<br>
**1.** The tool (which is just a dictionary of functions) has a key named "Buttons" that is equal to a table containing the instructions.<br>
**2.** A module named "Buttons" is placed in the tool's module and returns only a table containing the instructions.

The instructions table follows a very specific format which we'll now be going over.

# The basics
For each function you want your tool to have, create a table inside the table being returned. It needs to contain 3 pieces of data: The text to display in the interface, the name of the function in the tool (EX: function module.Go() -> "Go") and a table containing argument information. Each argument type has its own required pieces of data and has its own page in this wiki, but we'll be using the "Number" type for this example.
```lua
{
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
The toolbox would use this information to create a button labeled "A Function" that would take the user to a page containing two properties, "Count" and "AnotherVariable", and a RUN button. When the RUN button is clicked, the function in the associated tool named "Main" would be run. The arguments, in this case, will be passed in the order provided.

Functions will appear in the UI that they are in your Buttons module.
___
# Arguments
In order for the toolbox to build your UI, it needs to know what data to send to a function. This is where the "arguments" table comes in. **Scroll to the bottom of the page for the list of arguments & their documentation to know what properties they take and how they work.**

## Keys
Lets say you have a lot of arguments to pass, and you don't want your functions to look like
```lua
function TreeMaker2.Generate(Branches, Height, HeightDecrease, Height_Is_Percent, Rotation, Width, WidthDecrease, Iterations, LeafWidth, LeafSize, Bark, Leaves)
```
You may want to consider using keys. In each argument you add for a function in the Buttons module, along with properties such as type and label you can add one named "key" which is equal to a string.
```lua
{
	"A Function", "Main", {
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
			key = "another" -- This doesn't have to match the label, but it is recommended you keep them similar.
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
Now the example function above can look like
```lua
function TreeMaker2.Generate(packet)
```
If you want to use true key/value pairs for your arguments rather than using the "key" property, you may do so:
```lua
{
	"A Function", "Main", {
		count = {
			type = "Number",
			label = "Count",
			default = 3
		},
		another = {
			type = "Number",
			label = "Another Variable",
			default = 1
		},
	}
}
```
But take care in noting that the system will assign the "key" property based on the key used.

**Note that if ANY arguments have keys, the system will use the packet system. Any arguments without keys will be found via their numerical index.**
<br>Tip: Using custom lua types can help you keep track of what key/value pairs a packet will contain.

## runOnChange
The runOnChange property can be given to an argument and allows your tool to receive live updates for changes made to an argument's value in the UI.
```lua
runOnChange : (any)
```
When an argument's value is changed (EX: the user changes a number) runOnChange will executed and have the argument's new value sent as the only argument.
___
# Argument Types
Check each page to know what properties must be provided and what properties are optional. There's a lot you can do with these arguments, such as setting limits to number-based arguments or setting a maximum length to the string argument. Some argument types will also return single results while others will return a dictionary containing multiple pieces of data, such as CustomEnum and MinMaxVector3, while something like MouseClick changes the trigger for executing functions.

Boolean <br>
CFrame <br>
Color <br>
Dropdown / CustomEnum <br>
Enum <br>
FirstSelect <br>
Header <br>
Instance <br>
Instances <br>
Label <br>
Material <br>
MaterialVariant <br>
MinMax <br>
MinMaxSlider <br>
MinMaxVector2 <br>
MinMaxVector3 <br>
MouseClick <br>
Number <br>
Output <br>
Selection <br>
Slider <br>
String <br>
UDim <br>
UDim2 <br>
Vector2 <br>
Vector3 <br>