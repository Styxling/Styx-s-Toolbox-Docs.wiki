Creates a frame for you to place your own UI elements in, allowing for a vaster amount of customization. To get the Frame object, use the index "Frame" on the class returned by the constructor.

```lua
Page:Frame(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	height : number, -- optional; defaults to 40. The frame will always be as wide as the widget (minus the scroll bar)
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
}
```

## Basic Example
```lua
local frame = Page:Frame({
	height = 100
})
```

## Properties
```lua
frame.Height -- This can be read OR set to change the frame's height (as an alternative to the GetHeight and SetHeight methods)
frame.Frame -- The frame which you can place your own UIs inside.
```
It is not recommended that you change the frame object's size by directly setting the size property, as this will not rescale the surrounding UIs. Set the Height property of the frame argument type or use the relevant methods below instead.

## Methods
Uses the Basic Example as reference
```lua
frame:Hide() -- Hides the UI
frame:Show() -- Shows the UI
frame:GetHeight() -- Gets the height of the frame
frame:SetHeight(height : number) -- Sets the height of the frame
```

## Example of creating a frame and placing a custom UI inside it
```lua
-- Assume that the variable "Page" exists.

local frame = Page:Frame()
local content = Instance.new("Frame")
content.Frame = frame.Frame
frame:SetHeight(content.AbsoluteSize.Y)

```