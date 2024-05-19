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
function Util.GetCFrameFromMouseHit(raycastResult : RaycastResult) : CFrame
	-- Returns a CFrame based on the surface normal of a RaycastResult.
	-- Useful for placing objects so that their orientation matches that of the surface they're being placed on.

function Util.GetPercent(input : number, min : number, max : number) : number
	-- Returns a clamped number between 0 and 1 that describes how far between the min and max the input is. 
	-- For example, if input is 10, min is 0, and max is 20, the return value would be 0.5.
	-- If input is less than min, 0 is returned. If input is greater than max, 1 is returned.

function Util.Highlight(Color : Color3, Adornee : Instance, AutoVanish : boolean) : Highlight
	-- Creates a Highlight object with the given color. Adornee can be nil.
	-- If AutoVanish is true, the highlight will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.

function Util.Lerp(A : number, B : number, T : number) : number
	-- Lerps between A and B based on T which is a number between 0 and 1.
	-- https://en.wikipedia.org/wiki/Linear_interpolation

function Util.MergeDictionaries(AddTo : {}, AddFrom : {}, canOverWrite : boolean) : {}
	-- Merges contents from AddFrom into AddTo. If canOverWrite is true, contents in AddTo can be overwritten by those in AddFrom.
	-- Returns AddTo.

function Util.MinMaxRandom(Data : {min : number, max : number}) : number
	-- Accepts a dictionary with the keys min and max. Returns a random double between the two.

function Util.MouseHit(mouse : PluginMouse) : RaycastResult?
	-- Takes the plugin mouse as an argument. That can be gotten by any module by passing the string "mouse" to the BindableFunction named "Bindable" inside the PluginCore script.
	-- Returns a RaycastResult if a valid RaycastResult is created and the RaycastReult.Instance value is NOT nil.
	-- Note that this will ignore water.

function Util.NewStyxPart(Part : BasePart, CanCollide : boolean) : BasePart
	-- Clones a given BasePart and sets specific properties to those of Styxling's liking:
		-- Archivable = true
		-- CanCollide = CanCollide == true
		-- CanQuery = true
		-- CanTouch = false
		-- Anchored = true
	-- If no BasePart is provided, one is created.
	-- Clears attributes on the cloned part.

function Util.Random(Min : number, Max : number) : number
	-- Unlike math.random() which returns an integer, this returns a number that can have up to three decimal places.

function Util.Record(name : string, func : Function, ... : any) : any
	-- Does a ChangeHistoryService recording and wraps the provided function in a pcall before running it. If the toolbox's Unsafe Mode is enabled, the function will NOT be wrapped in a pcall and no recordings will be made to ChangeHistoryService.
	-- The name is used in the text argument for ChangeHistoryService:TryBeginRecording(string)
	-- Additional arguments passed will be sent to the provided function as arguments.

function Util.Round(x : number, p : number) : number
	-- Returns x but rounded based on p. P represents the nearest number divisible by to round to (EX: 10, 1, 0.1, 0.001, 0.0001)
	-- This means that if p is 0.2 and x is 10.578 it will return 10.6.
	-- Note that floating point errors may occur.

function Util.ScaleModel(model : Instance, scale : number, scaleNonBaseParts : boolean)
	-- Scales a model around its origin. If scaleNonBaseParts is true, lights will have their range scaled and SurfaceGuis will have their PixelsPerStud/CanvasSize scaled.

function Util.SelectionBox(Color : Color3, Adornee : Instance, AutoVanish : boolean) : SelectionBox
	-- Creates a SelectionBox with the given color. Adornee can be nil.
	-- If AutoVanish is true, the SelectionBox will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.

function Util.VanishEffect(Object : (Highlight | SelectionBox))
	-- Makes a Highlight or SelectionBox vanish before it is destroyed.
```