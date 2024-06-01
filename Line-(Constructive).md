Creates a line in the interface. This argument type returns nothing and is purely cosmetic.

```lua
Page:Line(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	height : number, -- optional; defaults to 9 pixels. Describes the size of the total container height the line is placed within.
	label : string, -- optional; doesn't appear anywhere and therefor is only used as one of the responses from the GetValueChangedSignal method
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```

## Basic Example
```lua
local label = Page:Label({
	text = "I'm here to talk to you about your car's extended warranty."
})
```

## Methods
Uses the Basic Example as reference
```lua
line:Hide() -- Hides the UI
line:Show() -- Shows the UI
line:GetHeight() -- Gets the height of the line's container
line:SetHeight(height : number) -- Sets the height of the line's container
line:GetValueChangedSignal(_function : (number, nil, {any}) -> nil) -- Sets up a custom listener that fires when the line's container height is changed. Sends the new value, the element's label text (which is nil unless you set a label property in the TypeData), and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```