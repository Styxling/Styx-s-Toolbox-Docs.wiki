# Main

To access from your tool's top-level module:
```lua
script.Parent.Parent.Utils.Main
```

The main function you'll need to know about is the "Record" function.
```lua
function Util.GetCFrameFromRaycastResult(raycastResult : RaycastResult) : CFrame
	-- Returns a CFrame based on the surface normal of a RaycastResult.
	-- Useful for placing objects so that their orientation matches that of the surface they're being placed on.

function Util.GetMaterialFromVariant(materialVariant : string) : (Enum.Material, MaterialVariant)
	-- Gets a Material and MaterialVariant from a string.
	-- Useful if you use the MaterialVariant element type and you want to make sure a BasePart's Material property is set to match the MaterialVariant property's BaseMaterial.
	-- If an invalid MaterialVariant name is provided, both return values will be nil

function Util.GetPercent(input : number, min : number, max : number) : number
	-- Returns a clamped number between 0 and 1 that describes how far between the min and max the input is. 
	-- For example, if input is 10, min is 0, and max is 20, the return value would be 0.5.
	-- If input is less than min, 0 is returned. If input is greater than max, 1 is returned.

function Util.Highlight(Color : Color3, Adornee : Instance, AutoVanish : boolean) : Highlight
	-- Creates a Highlight object with the given color. Adornee can be nil.
	-- If AutoVanish is true, the highlight will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.
	-- If you don't want to make the Highlight vanish right away, you can use Util.VanishHighlight(Highlight) at your leisure.

function Util.Lerp(A : number, B : number, T : number) : number
	-- Lerps between A and B based on T which is a number between 0 and 1.
	-- https://en.wikipedia.org/wiki/Linear_interpolation

function Util.MergeDictionaries(AddTo : {}, AddFrom : {}, canOverWrite : boolean) : {}
	-- Merges contents from AddFrom into AddTo. If canOverWrite is true, contents in AddTo can be overwritten by those in AddFrom.
	-- Returns AddTo.

function Util.MinMaxRandom(Data : {min : number, max : number}) : number
	-- Accepts a dictionary with the keys min and max. Returns a random double between the two. You can pass the dictionary sent by a MinMax element or a MinMaxSlider element to receive a new random number.

function Util.MinMaxVector3Random(Data : {min : Vector3, max : Vector3}) : Vector3
	-- Accepts a dictionary with the keys min and max which are both Vector3 values. Returns a Vector3 where each axis was randomly generated based on the same axis in the min and max values. You can pass the dictionary sent by a MinMaxVector3 element to receive a new random Vector3.

function Util.MinMaxVector2Random(Data : {min : Vector2, max : Vector2}) : Vector2
	-- Accepts a dictionary with the keys min and max which are both Vector2 values. Returns a Vector3 where each axis was randomly generated based on the same axis in the min and max values. You can pass the dictionary sent by a MinMaxVector2 element to receive a new random Vector2.

function Util.MouseHit(mouse : PluginMouse, dontIgnoreWater : boolean) : RaycastResult?
	-- Takes the plugin mouse as an argument. That can be gotten by any module by passing the string "mouse" to the BindableFunction named "Bindable" inside the PluginCore script.
	-- Returns a RaycastResult if a valid RaycastResult is created and the RaycastReult.Instance value is NOT nil.
	-- Note that this will ignore water unless dontIgnoreWater is true.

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
	-- Unlike math.random() which returns an integer, this returns a number that can have up to three decimal places..

function Util.Record(name : string, func : Function, ... : any) : (boolean, string | any)
	--[[ 
		Does a ChangeHistoryService recording and wraps the provided function in a pcall before running it. 
		If the toolbox's Unsafe Mode setting is enabled, the function will NOT be wrapped in a pcall and no 
		recordings will be made to ChangeHistoryService.
		The name is used in the text argument for ChangeHistoryService:TryBeginRecording(string)
		Additional arguments passed will be sent to the provided function as arguments.
		
		Returns a boolean stating if the function ran without error or not, followed by either an error message (string) if it errored or what the executed function returned if the function ran successfully
	]]
function Util.Round(x : number, p : number) : number
	-- Returns x but rounded based on p. P represents the nearest number divisible by to round to (EX: 10, 1, 0.1, 0.001, 0.0001)
	-- This means that if p is 0.2 and x is 10.578 it will return 10.6.
	-- Note that floating point errors may occur.

function Util.ScaleModel(model : Instance, scale : number, scaleNonBaseParts : boolean)
	-- Scales a model around its origin. If scaleNonBaseParts is true, lights will have their range scaled and SurfaceGuis will have their PixelsPerStud/CanvasSize scaled.

function Util.SelectionBox(Color : Color3, Adornee : Instance, AutoVanish : boolean) : SelectionBox
	-- Creates a SelectionBox with the given color. Adornee can be nil.
	-- If AutoVanish is true, the SelectionBox will fade away and be destroyed after 1.5 seconds; intended to be use as a visual effect.
	-- If you don't want to make the SelectionBox vanish right away, you can use Util.VanishEffect(SelectionBox) at your leisure.

function Util.ShuffleTable(_table : {}, newRandom : Random | nil)
	-- Randomizes a table given to it. If newRandom is nil, the util module will use its own Random instance.

function Util.VanishHighlight(Object : (Highlight | SelectionBox))
	-- Makes a Highlight or SelectionBox vanish before it is destroyed.
```