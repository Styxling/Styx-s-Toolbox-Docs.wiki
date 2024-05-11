## The basics
First, create a ModuleScript or use the one provided inside the template's "Tools" folder. This will go into your "Tools" folder. This ModuleScript is referred to as a tool.

Your module will need to return a set of functions. **To be crystal clear: these must be FUNCTIONS, not methods.** The toolbox cannot work _directly_ with custom classes.

If your tool needs to access the plugin mouse, it will need to get it from the toolbox's top-level plugin script. This is part of why that BindableEvent named Bindable exists! If you invoke the bindable and send through "mouse" as the first argument, it will return the plugin mouse.

If your tool doesn't need to be active at all times (EX: your tool does things via you clicking on places in the workspace, but you'd rather it not do that if you have another tool open) you'll need for your tool to have the following functions:
```lua
local tool = {}
function tool.Activate()
	-- Does something
end
				
function tool.Deactivate()
	-- Undoes something
end
	
return tool
```
Whenever the toolbox opens your tool (brings up its UI) it will run Activate and when the UI is closed it will run Deactivate. If these functions don't exist, the toolbox simply won't run them, so if you don't have a need for them don't feel inclined to include them.

## The BindableEvent
The BindableEvent gives you access to a few different plugin-specific methods that can only be accessed from the top level script.
```lua
Bindable:Invoke("save", Key, Value)
-- This will save data (the Value) to the plugin save data's json file under the key. Be mindful that plugin save data is stored in a single json file, so be extra careful about picking the key name!

Bindable:Invoke("load", Key)
-- This returns save data from the json file.

Bindable:Invoke("mouse")
-- Returns the plugin mouse.

Bindable:Invoke("open", Script)
-- Opens the Script/LocalScript/ModuleScript provided.

Bindable:Invoke(pluginMethod, ...)
-- Performs the provided plugin method and passes on the provided arguments.

```
[Plugin Methods](https://create.roblox.com/docs/reference/engine/classes/Plugin#summary-methods)

## The built-in Util
The toolbox comes packaged with some useful utility functions, some of which are critical to your tools.
To access it from your tool, the pathway from your top-level module to the main Util module is:
```lua
script.Parent.Parent.Utils.Main
```
The main function you'll need to know about is the "Record" function.
```lua
Util.GetCFrameFromMouseHit(raycastResult : RaycastResult) : CFrame
	-- Returns a CFrame based on the surface normal of a RaycastResult.
	-- Useful for placing objects so that their orientation matches that of the surface they're being placed on.

Util.GetNumberFromTextbox(TextBox : TextBox, MinValue : number, MaxValue : number) : number
	-- Gets a number from a textbox's Text property. If no number is found, it will try to get a number from the
	-- PlaceholderText property.
	-- MinValue and MaxValue are each optional.

Util.GetPercent(input : number, min : number, max : number) : number
	-- Input a number between between min and max and figure out how far, in percentage, that number is between the two.
	-- 0% = min, 100% = max.
	-- The input is clamped by the min and max values!

Util.MinMaxRandom(Data : {min : number, max : number}) : double
	-- Accepts a table with the keys min and max. Returns a random double between the two by multiplying both numbers by 1000 then dividing the random number by 1000
	-- "rand" is a custom type seen below.
	-- Used by some UIs for cleaner code.

Util._getRotationBetween(u : Vector3, v : Vector3, axis : Vector3) : CFrame
	-- Companion to Util._getSurfaceCF.

Util._getSurfaceCF(part : BasePart, wnormal : Vector3) : CFrame
	-- Companion to Util.GetCFrameFromMouseHit. Returns the CFrame of the surface normal.

Util.Highlight(Color : Color3, Adornee : Instance, AutoVanish : boolean) : Highlight?
	-- Creates a Highlight object with the given color. Adornee can be nil.
	-- If AutoVanish is true, the highlight will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.

Util.Lerp(A : number, B : number, T : number) : number
	-- Lerps between A and B based on T which is a number between 0 and 1.
	-- https://en.wikipedia.org/wiki/Linear_interpolation

Util.MergeDictionaries(AddTo : {}, AddFrom : {}, canOverWrite : boolean) : {}
	-- Merges contents from AddFrom into AddTo. if canOverWrite is true, contents in AddTo can be overwritten!
	-- Returns AddTo.

Util.MouseHit(mouse : Mouse) : RaycastResult?
	-- Takes the plugin mouse as an argument. That can be gotten by any module by passing the string "mouse" to
	-- the BindableFunction named "Bindable" inside the PluginCore script.
	-- Returns a RaycastResult if a valid RaycastResult is created and the RaycastReult.Instance value is NOT nil.

Util.ScaleModel(model : Instance, scale : number, AutoVanish : boolean)
	-- Scales a model with math.

Util.SelectionBox(Color : Color3, Adornee : Instance, AutoVanish : boolean) : SelectionBox
	-- Creates a SelectionBox with the given color. Adornee can be nil.
	-- If AutoVanish is true, the SelectionBox will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.

Util.Random(Min : number, Max : number) : double
	-- Returns a double between the Min and Max arguments.	

Util.Record(name : string, func : Function, ... : any) : any
	-- Does a ChangeHistoryService recording.
	-- The string is used in the text argument for ChangeHistoryService:TryBeginRecording(string)
	-- The provided function will be wrapped in a pcall. The ... represents any arguments you want to pass to the function.
	-- Note that if the toolbox is in Unsafe Mode, changes will NOT be recorded and the function won't be wrapped in a pcall.

Uril.Round(x : number, p : number)
	-- Returns x but rounded based on p. P represents the digit place to round to (EX: 10, 1, 0.1, 0.001, 0.0001)
	-- P can be any number you want; if P were set to 2, x would be rounded to the nearest number divisible by 2.
```