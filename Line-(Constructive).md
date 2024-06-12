Creates a line in the interface. This argument type returns nothing and is purely cosmetic.

```lua
Page:Line(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	height : number, -- optional; defaults to 9 pixels. Describes the size of the total container height the line is placed within.
	label : string, -- optional; doesn't appear anywhere and therefor is only used as one of the responses from the GetValueChangedSignal method
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any} -- optional
}
```
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local line = Page:Line()
```

## Methods
Uses the Basic Example as reference
```lua
line:Hide() -- Hides the UI
line:Show() -- Shows the UI
line:GetHeight() -- Gets the height of the line's container
line:SetHeight(height : number) -- Sets the height of the line's container
line:GetValueChangedSignal(_function : (number, nil, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the line's container height is changed. Sends the new value, the element's label text (which is nil unless you set a label property in the TypeData), and the metadata table if one exists for the element.
```