Delivers a CFrame value.

```lua
Page:CFrame(Data : InputProperties) -- Constructor method of Page
```
_This element has the alias "Cframe" as an anti-frustration measure._

## InputProperties
```lua
InputProperties = {
	label : string,
	default : CFrame | Vector3, -- If no default value is provided, this will default to CFrame.new(0, 0, 0)
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local cframe = Page:CFrame({
	label = "Position",
	default = CFrame.new(0, 0, 0) -- Can also be a Vector3 value
})
```

## Methods
Uses the Basic Example as reference
```lua
cframe:Hide() -- Hides the UI
cframe:Show() -- Shows the UI
cframe:GetValue() -> CFrame -- Gets the current value
cframe:SetValue(value : CFrame) -- Sets the current value
cframe:GetValueChangedSignal(_function : (CFrame, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```