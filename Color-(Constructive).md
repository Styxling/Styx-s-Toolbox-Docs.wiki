Delivers a Color3 value.

```lua
Page:Color(Data : InputProperties) -- Constructor method of Page
```
_This element has the alias "Color3" as an anti-frustration measure._

## Input Properties
```lua
InputProperties = {
	label : string,
	default : Color3 | BrickColor, -- If no default value is provided, this will default to Color3.new(1, 1, 1)
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local color = Page:Color({
	label = "Paint Color",
	default = Color3.fromRGB(0, 85, 255) -- Can also be a BrickColor value
})
```

## Methods
Uses the Basic Example as reference
```lua
color:Hide() -- Hides the UI
color:Show() -- Shows the UI
color:GetValue() -> Color3 -- Gets the current value
color:SetValue(value : Color3) -- Sets the current value
color:GetValueChangedSignal(_function : (Color3, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```