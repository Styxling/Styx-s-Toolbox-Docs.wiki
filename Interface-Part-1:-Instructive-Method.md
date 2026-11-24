One of the key features of the toolbox is its built-in interface and ability to construct an interface for your tools. Of the two methods to achieve this, the Instructive Method is fairly simple at the cost of allowing less control over the interface after it has been generated.

To start, create a table inside the value returned by your module named "GUI". In here is where we'll put the instructions. The contents of this table must follow a very specific format which we'll now be going over.

_There's an example at the bottom of the page to help illustrate how everything fits together._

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

tool.GUI = {
	{ -- Page
		label = "Say Something",
		_function = "SaySomething", -- This can be the name of a function within "tool" since "tool" is returned by the module
		elements = {
			{
				type = "String",
				label = "Input",
				default = "Something" -- I'm hilarious
			}
		}
	},
	
	{ -- Page
		label = "Say Something A Lot",
		_function = tool.SaySomethingALot,
		elements = {
			{
				type = "String",
				label = "Input",
				default = "Something A Lot" -- I'm hilarious
			},
			{
				type = "Number",
				label = "Number",
				default = 5,
				limits = {
					min = 1,
					-- no maximum
				}
			}
		}
	},
}

return tool
```

</details>

# The basics
For each function you want your tool to have, create a new table inside the GUI table. It needs to contain 3 pieces of data: The text to display in the interface, the function in the tool (This can also be a string. EX: function module.Main() -> "Main") and a table containing element information. Each element type has its own required pieces of data and has its own page in this wiki, but we'll be using the "Number" type for this example.
```lua
{ -- This table goes directly into the table named "GUI". The order you put these tables in changes the order they'll appear in the Toolbox's UI.
	label = "A Function", 
	_function = "Main", 
	elements = {
		{ -- This table is an element. The table's contents are the element's Input Properties.
			type = "Number", -- The type of element
			label = "Count", -- What the element will appear labeled as in the UI
			default = 3 -- The default value. This is always optional
		},
		{ -- This table is another element
			type = "Number",
			label = "AnotherVariable",
			default = 1
		},
	}
}
```
The toolbox would use the information in the above example to create a button labeled "A Function" that would take the user to a page containing two properties ("Count" and "AnotherVariable"), and a RUN button. When the RUN button is clicked, the function in the associated tool named "Main" will be run. The elements, in this case, will be passed in the order provided.

## Removing the run button.
If you don't want the default run button, you may remove it by adding the noRunButton property and setting it to true. Note that if you have a MouseClick element in your elements then the run button will be hidden anyway as the system will instead run the function when the user clicks their mouse. 

```lua
{
	label = "A Function", 
	_function = tool.Main,
	noRunButton = true,
	elements = {
	-- Put elements here
	}
}
```
___
# Elements
In order for the toolbox to build your UI, it needs to know what data to send to a function. This is where the "elements" table comes in.

Check each element type's page to know what input properties must be provided and what properties are optional. There's a lot you can do with these elements, such as setting limits to many number-based types or minimum/maximum length for a string element. 

Some element types will return single results while others will return a dictionary containing multiple pieces of data, such as Dropdown and MinMaxVector3, while something like MouseClick changes the trigger for executing functions. Some element types return nothing at all and are therefor considered cosmetic elements.

_Note that not all properties for each type are listed on their pages; some universal properties are listed further below on this page, such as [keys](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys), [onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange), and [metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)._

### Main Types
[Boolean](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Boolean-(Instructive)) <br>
[BrickColor](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/BrickColor-(Instructive)) <br>
[CFrame](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/CFrame-(Instructive)) <br>
[Color](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Color-(Instructive)) <br>
[Dropdown / CustomEnum](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/CustomEnum-(Instructive)) <br>
[Enum](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Instructive)) <br>
[Instances](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)) <br>
[Material](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Material-(Instructive)) <br>
[MaterialVariant](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MaterialVariant-(Instructive)) <br>
[MinMax](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMax-(Instructive)) <br>
[MinMaxSlider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxSlider-(Instructive)) <br>
[MinMaxVector2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector2-(Instructive)) <br>
[MinMaxVector3](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MinMaxVector3-(Instructive)) <br>
[MouseClick](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/MouseClick-(Instructive)) <br>
[Number](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Number-(Instructive)) <br>
[Selection](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Selection-(Instructive)) <br>
[Slider](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Slider-(Instructive)) <br>
[String](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/String-(Instructive)) <br>
[UDim](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/UDim-(Instructive)) <br>
[UDim2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/UDim2-(Instructive)) <br>
[Vector2](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Vector2-(Instructive)) <br>
[Vector3](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Vector3-(Instructive)) <br>

### Cosmetic Types
[Header](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Header-(Instructive)) <br>
[Label](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Label-(Instructive)) <br>
[Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Instructive)) <br>

### Other Types
[Button](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Button-(Instructive)) <br>
[Output](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Output-(Instructive)) <br>

Arguments will be delivered to functions in the order you have them in the "elements" table _unless_ you use **keys**.

## Keys
Lets say you have a lot of arguments to pass, and you don't want your functions to look like
```lua
function TreeMaker2.Generate(Branches, Height, HeightDecrease, Height_Is_Percent, Rotation, Width, WidthDecrease, Iterations, LeafWidth, LeafSize, Bark, Leaves)
```
You may want to consider using keys. Keys are an input property of an element that changes how element return values are passed to your functions.
```lua
{
	label = "A Function", 
	_function = "Main", 
	elements = {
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

**Note that if ANY elements have keys, the toolbox will use the packet system for the function. Any elements without keys will be found via their numerical index.**
<br>Tip: Using custom lua types can help you keep track of what key/value pairs a packet will contain.

## onChange
The onChange property allows your tool to receive live updates for changes made to an element's stored value. For example:
```lua
onChange = function(value, label, metaData)
	print(value)
end
```
When an element's stored value is changed (EX: the user changes a number) onChange will executed and have the element's new value, the element's name (label property), and the element's metaData property sent as arguments.

## metaData
The metaData property is an optional additional property that can contain any information you want it to. It is sent an element's onChange function when the function is one if the onChange property was set. It exists so that, if the element's label isn't specific enough to identify the source of the signal, your code can use the metaData to identify the source and know what to do with it.

Example:
```lua
metaData = {id = 1} -- metaData can be set to anything you want, not just a table
```

## Creating A New Widget
Tools are allowed to have their own widget. This is achieved by adding the "widget" property to the top-level table and setting it to true. See the Advanced Example below for an example that includes this.

Note that if multiple tools that use the mouse are open, mouse clicks will be detected by both tools. Therefor, it is recommended that you only create independent widgets for tools that do not use mouse inputs to execute functions.

# Advanced Example

<details>
<summary>Click to expand</summary>

```lua
local Plugin = {}

function Plugin.Add(num, num2)
	print(num + num2)
end

Plugin.GUI = {
	widget = true, -- This will tell the toolbox to make this tool have its own widget. Fancy!
	{
		label = "Add Two Numbers", 
		_function = Plugin.Add, -- If Plugin.Add hasn't been declared yet, the page won't work correctly
		elements = {
			{
				type = "Number",
				label = "Number 1",
				default = 3
			},
			{
				type = "Number",
				label = "Number 2",
				default = 1
			},
		}
	},

	{
		label = "Subtract Two Numbers", 
		_function = "Sub", -- Using a string allows you to declare the function anywhere in the tool's top-level script, before or after the GUI table is created.
		elements = {
			{
				type = "Number",
				label = "Number 1",
				default = 3,
				key = "num_1"
			},
			{
				type = "Number",
				label = "Number 2",
				default = 1,
				key = "num_2",
				metaData = {
					anything = "can be put here",
					imANumber = true
				},
				onChange = function(value, name, metaData)
					print(value)
					print(name)
					print("MetaData:")
					for i, v in pairs(metaData) do
						print(tostring(i).." = "..tostring(v))
					end
				end,
			},
		}
	}
}

function Plugin.Sub(data)
	print(data.num_1 - data.num_2)
end

return Plugin
```
</details>

# Next Steps
You may want to pass on by the [Utility Modules](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Utility-Modules) page, but otherwise you should be ready to [test your tool](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Testing-&-Publishing).